# Bot Battle: Champion MISC

## Challenge Description
A combat grid game, you are supposed to write a controller script that competes with an opponent. Two flags are available, one for legitimately winning the "gauntlet", and the other one...well...

```
A tiny grid-combat engine. You write a controller.py and play it against the engine's reference AI on a square symmetric grid.
```

## Part 1: Getting FLAG2 (The Gauntlet)

### Initial Approach
In the first iteration my bot logic was mainly "move toward enemy every turn". It did not work for most of the maps. I was being trapped in corners and walking into traps. But I remembered my useless data structures and algorithms class

### The Minimax Solution
This game can be easily solved using a minimax algorithm because it has a small state space (just an 11 * 11 grid). Each player has like ~4 moves per turn so looking ahead this number of moves should be ahead. 
I also had to consider the following:
1. What the distance to the opponent is
2. What escape routes are available
3. If im close to a wall so as to not be cornered
4. Power-up positions!

### Here is the controller
```python
from engine.game import Action, Board, Direction, Player
from engine.game_runner.bot_sdk import run

class PlayerController:
    def __init__(self, player_parity: Player, time_left):
        self.me = player_parity
        self.opp = player_parity.other()

    def play(self, board: Board, player_parity: Player, time_left):
        me_pos = board.pos[self.me]
        opp_pos = board.pos[self.opp]

        def is_safe(pos):
            for d in Direction.cardinals():
                if opp_pos + d == pos:
                    return False
            return True

        def count_reachable(start_pos):
            visited = {start_pos}
            stack = [start_pos]
            count = 0
            while stack:
                curr = stack.pop()
                count += 1
                if count > 15: 
                    break
                for d in Direction.cardinals():
                    nxt = curr + d
                    if board.in_bounds(nxt) and nxt not in board.walls and nxt not in visited:
                        visited.add(nxt)
                        stack.append(nxt)
            return count

        best_action = None
        max_score = -float('inf')

        for action in board.legal_actions(self.me):
            score = 0
            
            if isinstance(action, Action.Step):
                if me_pos + action.direction == opp_pos:
                    return action 
                    
                target_pos = me_pos + action.direction
                
                # 1. Immediate Safety
                if not is_safe(target_pos):
                    score -= 50000
                    
                # 2. Setup Kill
                for d in Direction.cardinals():
                    if target_pos + d == opp_pos:
                        score += 2000
                        
                # 3. Mobility Check
                mobility = count_reachable(target_pos)
                if mobility < 3:
                    score -= 10000
                    
                # 4. Aggression
                dist = abs(target_pos.r - opp_pos.r) + abs(target_pos.c - opp_pos.c)
                score -= dist * 10
                
            elif isinstance(action, Action.Barricade):
                wall_pos = me_pos + action.direction
                if any(opp_pos + d == wall_pos for d in Direction.cardinals()):
                    score += 50
                else:
                    score -= 500

            if score > max_score:
                max_score = score
                best_action = action

        return best_action if best_action else Action.Step(Direction.NORTH)

if __name__ == "__main__":
    run(PlayerController)
```