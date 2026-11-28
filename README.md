# Reversi
My implementation of Reversi, which was the third deliverable for the MAC 2166 discipline taught at the Escola Politécnica of the University of São Paulo (The Engineering School) in 2002.

---

## Code & AI Analysis

> **Analysis Date:** 2026-11-27  
> **Model:** Gemini 4 Neon (High)

### 1. How the AI Algorithm Works

The AI in [reversi.c](reversi.c) ("Pothelo") is a **1-ply lookahead heuristic** with random tie-breaking, combining positional square weights with opponent mobility/opportunity minimization across four functions:

1. **Static Positional Weight Table — [`novo_valor()`](reversi.c#L95-L135)**  
   Assigns every square on the 8×8 board a strategic weight:

   ```text
    50  -1   2   5   5   2  -1  50
    -1 -10   1   1   1   1 -10  -1
     2   1   1   1   1   1   1   2
     5   1   1   1   1   1   1   5
     5   1   1   1   1   1   1   5
     2   1   1   1   1   1   1   2
    -1 -10   1   1   1   1 -10  -1
    50  -1   2   5   5   2  -1  50
   ```

   Corners are heavily rewarded (`50`), edges are rewarded (`2`, `5`), interior squares are neutral (`1`), C-squares adjacent to corners are penalized (`-1`), and X-squares diagonally adjacent to corners are heavily penalized (`-10`).

2. **Move Valuation — [`verifica_peca()`](reversi.c#L236-L273) & [`verifica_jogada()`](reversi.c#L284-L330)**  
   For a candidate move `(i, j)`, walks all 8 directions that have an adjacent opponent piece. For each direction that brackets opponent pieces with a friendly piece, it sums the `valor` weights of the flipped pieces plus `valor[i][j]`.

3. **Opponent Opportunity Penalty — [`valor_oponente()`](reversi.c#L342-L369)**  
   Copies the board, applies the candidate move, then scans all 64 squares and **sums** `verifica_jogada()` for every reply available to the opponent. The goal is to leave the opponent with as few high-value options as possible.

4. **Scoring & Tie-Breaking — [`analisa_jogo()`](reversi.c#L389-L456) & [`main()`](reversi.c#L600-L645)**  
   Every candidate move is scored as:

   ```text
   score(i, j) = 2 * verifica_jogada(i, j) - valor_oponente(i, j)
   ```

   Moves tied for the highest score are stored in `melhor_ij[30][2]`, and `main()` selects one at random (used for both computer turns and the `[U]` move-suggestion command).

---

### 2. Critical Bugs in the Implementation

1. **Legal moves can be rejected as illegal (breaks game rules)** — [`verifica_peca()`](reversi.c#L268), [`analisa_jogo()`](reversi.c#L418), [`usuario()`](reversi.c#L519)  
   The code checks `verifica_jogada(...) == 0` to decide whether a move is illegal (conflating legality with heuristic score). Because the weight table contains negative values (`-1` and `-10`), a legal move's weighted sum can equal `0`.
   - *Concrete example:* Playing on any C-square such as `B1` (`valor = -1`) when it captures a single interior piece such as `C2` (`valor = +1`) returns `1 + (-1) = 0`.
   - `usuario()` refuses the legal move with `"ERRO: Jogada invalida pois captura 0 pecas."`
   - `analisa_jogo()` counts it as invalid (`aj_invalidos++`), which can skip a player's turn or prematurely end the game.

2. **Placed square's weight is counted once *per capturing direction*** — [`verifica_peca()`](reversi.c#L268)  
   `vp_valor_pecas += vp_valor[vp_i_aux][vp_j_aux];` runs inside `verifica_peca()`, which is invoked once per capturing direction. A corner move capturing along 2 or 3 directions scores `+100` or `+150` instead of `+50`; an X-square capturing along 2 directions scores `-20` instead of `-10`.

3. **`RAND_MAX + 1` signed integer overflow → negative array index on modern Linux** — [`main()`](reversi.c#L609), [`main()`](reversi.c#L639)  
   ```c
   ale = 0+(ale_fim)*(double)rand()/(RAND_MAX+1);
   ```
   On 2002 Windows compilers where `RAND_MAX == 32767`, `RAND_MAX + 1` fit in a 32-bit `int`. On Linux/glibc where `RAND_MAX == INT_MAX` (`2147483647`), `(RAND_MAX + 1)` triggers signed integer overflow and wraps to `-2147483648` before conversion to `double`. Whenever `ale_fim >= 2` and `rand()` is large enough, `ale` becomes negative and indexes out-of-bounds stack memory in `melhor_ij[ale]`. (With default seed `1` on glibc, the very first AI turn with 4 symmetric opening moves produces `ale = -3`.)

4. **RNG is never seeded** — [`reversi.c`](reversi.c#L19)  
   `<time.h>` is included for random move selection, but `srand(time(NULL))` is never called, so `rand()` always starts from seed `1` and makes identical tie-breaking choices every run.

5. **Unsafe `-1000` sentinel & potential uninitialized `aj2_i` / `melhor_ij`** — [`analisa_jogo()`](reversi.c#L398-L437)  
   - Because `valor_oponente()` sums all opponent moves (with multi-counted corners), `aj_valor_novo` can theoretically fall below `-1000`. If all moves score `< -1000`, `melhor_ij` is never populated (remaining stack garbage) while `analisa_jogo()` still reports valid moves exist.
   - If the first valid move ever scores exactly `-1000`, `aj_valor_novo >= aj_valor_antigo` executes without entering `if (aj_valor_novo > aj_valor_antigo)`, writing to `aj_melhor_ij[aj2_i]` with uninitialized `aj2_i`.

6. **No bounds checking on `melhor_ij[30][2]`** — [`analisa_jogo()`](reversi.c#L434-L436), [`main()`](reversi.c#L605), [`main()`](reversi.c#L635)  
   A Reversi position can theoretically have up to 33 legal moves, and neither insertion (`aj2_i++`) nor the sentinel loops (`while(melhor_ij[i][0] != -1)` / `> -1`) check `i < 30`.

---

### 3. Fundamental Flaws in the AI Strategy

1. **Summing all opponent moves instead of Minimax (and negative-score inversion)** — [`valor_oponente()`](reversi.c#L362)  
   `valor_oponente()` sums the scores of *every* legal opponent reply rather than taking the opponent's **best** reply:
   - *Negative-score inversion:* Opening up an optional X-square move for the opponent (score `-9`) reduces `valor_oponente` by `9`, which **adds `+9` to your move's score**, even though the opponent would not voluntarily play there.
   - *Absurd consequence:* Giving the opponent an optional X-square (`valor_oponente = -9` → `+9` bonus) scores better than **forcing the opponent to pass** (`valor_oponente = 0`).
   - *Masking blunders:* Handing the opponent a corner (`+50`) while also opening bad X-squares (`-10` each) partially cancels out in the sum, even though the opponent will simply take the corner.

2. **Static weights never adapt to board state or game phase**  
   - Once a corner is occupied, its adjacent C- and X-squares are no longer dangerous (and are often stable, strong squares), yet `valor` keeps penalizing them (`-1`, `-10`) for the entire game.
   - There is no endgame transition to maximize final disc count in the last ~10–14 moves, so the AI can lose winning endgames by avoiding negatively weighted squares that flip many discs.
   - `2 * verifica_jogada` encourages greedy early disc-flipping (building frontier discs), only partially offset by `valor_oponente`.

3. **1-ply horizon effect**  
   Looking only one move ahead prevents the AI from seeing 2-move tactical traps (such as forcing moves that surrender a corner on the next turn).

---

### 4. Minor UI & C Hygiene Issues

- **Stale score printed after the computer moves** ([`main()`](reversi.c#L642-L644)): `estrelas` and `bolas` are computed *before* the computer executes its move on line 642, so line 643 prints the pre-move score right above the post-move board.
- **Fragile input loop & EOF infinite loop** ([`usuario()`](reversi.c#L478)): `scanf(" %c%c", ...)` does not check its return value (infinite loop on EOF/Ctrl-D) and leaves extra characters in `stdin` on inputs longer than 2 characters, causing cascading errors. Additionally, command `[J]` (swap sides) is implemented in `usuario()`/`main()` but omitted from the prompt menu and help text.
- **Save/load robustness** ([`salva_jogo()`](reversi.c#L146), [`recarrega_jogo()`](reversi.c#L190-L224), [`main()`](reversi.c#L584-L587)): `fopen(..., "w")` is not null-checked; `recarrega_jogo()` does not validate `fscanf` return values or handle newlines/truncated files; and reloading a game where the human has no legal moves silently skips printing `"Jogo restaurado"` and the board.
