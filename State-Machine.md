```mermaid
graph TD;
    Commands-->Moves;
    Commands-->Switch;
    Moves-->UsedMove;
    Switch-->UsedMove;
    UsedMove-->SwicthOutKoed;
    UsedMove-->YouWin;
    UsedMove-->YouLose;
    SwicthOutKoed-->Commands
```