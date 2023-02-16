Consider the following diagram:

```mermaid
graph TD;
    Commands-->Moves;
    Commands-->Switch;
    Moves-->UsedMove;
    Switch-->UsedMove;
    UsedMove-->SwicthOutKOed;
    UsedMove-->YouWin;
    UsedMove-->YouLose;
    SwicthOutKoed-->Commands
```

## States
Commands: Choose whether to fight, switch, use item etc.
Moves: Choose a move to use.
Switch: Choose a unit to switch into.
UsedMove: A sequence of all units, each using their own moves.
SwitchOutKOed: Choose available units to replace those KOed.
YouWin: You've defeated (all) your opponents.
YouLose: You're out of Pokémon and whited out!