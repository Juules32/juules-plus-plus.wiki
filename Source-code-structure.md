I know what you're thinking - one big file, really?
Yes. I've found it to be simpler this way;
- Faster compilation times
- No annoying header files with decentralized code

## Implementation Considerations
The engine is implemented with UCI integration in mind, so a global state (enclosed in the `state` namespace) is used to maintain information about the position.

## Performance Considerations
- [Bitboards](https://www.chessprogramming.org/Bitboards)
- Bitwise [Move Encoding](https://www.chessprogramming.org/Encoding_Moves)
- [Magic Bitboards](https://www.chessprogramming.org/Magic_Bitboards), an amazing way to generate slider moves fast
- Rudimentary [Piece-Square Tables](https://www.chessprogramming.org/Piece-Square_Tables)
- [MVV-LVA](https://www.chessprogramming.org/MVV-LVA)
- [Quiescence Search](https://www.chessprogramming.org/Quiescence_Search)
- [Negamax](https://www.chessprogramming.org/Negamax) as an implementation of [Minimax](https://www.chessprogramming.org/Minimax)
- [Alpha-Beta Pruning](https://www.chessprogramming.org/Alpha-Beta)
- [History Heuristic](https://www.chessprogramming.org/History_Heuristic)
- [Killer Heuristic](https://www.chessprogramming.org/Killer_Heuristic)
- [Principal Variation Table](https://www.chessprogramming.org/Principal_Variation)