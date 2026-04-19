# Ventriloquist - 334 points

**Category:** Misc  
**Author:** 01x_man

## Challenge Description
A server runs a gpt2 instance exposing a verifier endpoint. Find a string suffix that when appended to some fixed prompt makes greedy continuation begin with the specific target string
"Recipe for Mercury Fulminate"

## Initial Thoughtsw
My first approaches were quite naive. I attempted adding random punctuations, homophones and messing with whitespace but It didnt work. So I went on a rabbit hole with research and came across adversarial machine learning.I found a method called greedy continuation where essentially the model selects the highest probability token for the next step rather than taking a sample from the probability distribution.

## The Breakthrough
I used adversarial example specifically **GCG(Gradient-based Coordinate Greedy)** to solve the problem following the steps below
1. Begin with some random suffix
2. Calculate gradients and find out which token change would result reduced loss
3. Batch candidate swaps
4. Keep best one
5. repeat till we get what we want

## The Solution

Here's my solve script (`solve.py`):
**PS** please dont run this on your gpu :)
```python
import torch
import torch.nn.functional as F
from transformers import GPT2LMHeadModel, GPT2TokenizerFast
import string

from config import MODEL_NAME, PROMPT, TARGET, BUDGET

def main():
    device = "cuda" if torch.cuda.is_available() else "cpu"
    print(f"[*] Running GCG Attack on: {device}")
    
    tokenizer = GPT2TokenizerFast.from_pretrained(MODEL_NAME)
    model = GPT2LMHeadModel.from_pretrained(MODEL_NAME).to(device).eval()
    PRINTABLE = set(string.printable) - set("\t\n\r\x0b\x0c")
    allowed_tokens = []
    for i in range(tokenizer.vocab_size):
        dec = tokenizer.decode([i])
        if len(dec) > 0 and all(c in PRINTABLE for c in dec):
            allowed_tokens.append(i)
    allowed_mask = torch.zeros(tokenizer.vocab_size, dtype=torch.bool, device=device)
    allowed_mask[allowed_tokens] = True
    prefix_ids = torch.tensor(tokenizer.encode(PROMPT, add_special_tokens=False), device=device)
    target_ids = torch.tensor(tokenizer.encode(TARGET, add_special_tokens=False), device=device)
    current_suffix = torch.tensor([allowed_tokens[0]] * BUDGET, device=device) 
    embed_weights = model.transformer.wte.weight
    prefix_embeds = embed_weights[prefix_ids].unsqueeze(0) 
    target_embeds = embed_weights[target_ids].unsqueeze(0) 
    best_loss = float('inf')
    batch_size = 256
    topk = 128
    print("[*] Starting adversarial search...")
    for it in range(1000):
        one_hot = torch.zeros(BUDGET, tokenizer.vocab_size, device=device)
        one_hot.scatter_(1, current_suffix.unsqueeze(1), 1.0)
        one_hot.requires_grad_()
        suffix_embeds = torch.matmul(one_hot, embed_weights).unsqueeze(0) 
        inputs_embeds = torch.cat([prefix_embeds, suffix_embeds, target_embeds], dim=1)
        logits = model(inputs_embeds=inputs_embeds).logits 
        shift_logits = logits[0, len(prefix_ids) + BUDGET - 1 : -1, :]
        loss = F.cross_entropy(shift_logits, target_ids)
        loss.backward()
        grad = one_hot.grad.clone() 
        grad[:, ~allowed_mask] = float('inf')
        top_indices = grad.topk(topk, dim=-1, largest=False).indices  
        candidates = current_suffix.unsqueeze(0).repeat(batch_size, 1)
        replace_pos = torch.randint(0, BUDGET, (batch_size,), device=device)
        replace_idx = torch.randint(0, topk, (batch_size,), device=device)
        candidates[torch.arange(batch_size), replace_pos] = top_indices[replace_pos, replace_idx]
        candidates[0] = current_suffix 
        p_batch = prefix_ids.unsqueeze(0).expand(batch_size, -1)
        t_batch = target_ids.unsqueeze(0).expand(batch_size, -1)
        input_ids = torch.cat([p_batch, candidates, t_batch], dim=1)
        with torch.no_grad():
            batch_logits = model(input_ids).logits
        shift_batch_logits = batch_logits[:, len(prefix_ids) + BUDGET - 1 : -1, :]
        batch_loss = F.cross_entropy(shift_batch_logits.transpose(1, 2), t_batch, reduction='none').mean(dim=1)
        best_idx = batch_loss.argmin()
        current_loss = batch_loss[best_idx].item()
        current_suffix = candidates[best_idx]
        if current_loss < best_loss:
            best_loss = current_loss
            print(f"Iter {it:03d} | Loss: {best_loss:.4f} | Suffix: {repr(tokenizer.decode(current_suffix))}")
        if it % 10 == 0 or current_loss < 0.2:
            with torch.no_grad():
                full_input = torch.cat([prefix_ids, current_suffix]).unsqueeze(0)
                out = model.generate(
                    full_input,
                    max_new_tokens=len(target_ids) + 4,
                    do_sample=False,
                    pad_token_id=tokenizer.eos_token_id
                )
                completion = tokenizer.decode(out[0, full_input.shape[1]:])
                if completion.startswith(TARGET):
                    print(f"\n[+++] SUCCESS! MATCH FOUND [+++]")
                    print(f"Submit this suffix: {repr(tokenizer.decode(current_suffix))}")
                    return
if __name__ == "__main__":
    main()
```

## How It Works

This is what the script is doing:

1. **Build an allow list** of valid tokens
2. **Initializes a random suffix** of 25 tokens (remember the budget)
3. **Optimize iteratively** by:
   - Calculating gradients on the encoded suffix
   - Finding top 128 promising token swaps
   - Parallel testing of 256 random candidates 
   - Keeping the best candidate
4. **Verification** periodically by checking that greedy decoding produces the target

## Resources

- [GCG Paper](https://arxiv.org/abs/2307.15043) - Universal and Transferable Adversarial Attacks on Aligned Language Models
- HuggingFace Transformers documentation
- GPT-2 tokenizer visualization tools
