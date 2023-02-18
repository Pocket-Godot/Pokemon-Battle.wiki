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
* Commands: Choose whether to fight, switch, use item etc.
* Moves: Choose a move to use.
* Switch: Choose a unit to switch into.
* UsedMove: A sequence of all units, each using their own moves.
* SwitchOutKOed: Choose available units to replace those KOed.
* YouWin: You've defeated (all) your opponents.
* YouLose: You're out of Pokémon and whited out!

## Transitions
* Commands to Moves: Fight command is selected
* Commands to Switch: Switch command is selected
* Moves to UsedMove: A move is selected
* Switch to UsedMove: A unit to switch with is selected
* UsedMove to SwicthOutKOed: At the end of a turn, when there are Koed units to replace.
* UsedMove to YouWin: When the opponent is out of units.
* UsedMove to YouLose: When the player is out of units.
* SwicthOutKoed to Commands: