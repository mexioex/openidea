# Interaction evidence: Java postfix `.var`

Screen recordings demonstrating the `new HashMap<>().var` fix (PR #9380).
Each clip types the same expression in the same Java file (`com.example.test.Main`)
and shows the result. Watch in order; the last one is the fixed behaviour.

| #   | Clip                                       | OpenIDEA    | java-analyzer | Result                                                            |
| --- | ------------------------------------------ | ----------- | ------------- | ----------------------------------------------------------------- |
| 00  | `00-baseline-both-main.mp4`                | main        | main          | Refactor fails — "Selected block should represent an expression"  |
| 01  | `01-main-openidea-java-analyzer-fix1.mp4`  | main        | first fix     | Only the server-side fix; still not enough                        |
| 02  | `02-main-openidea-java-analyzer-fix2.mp4`  | main        | second fix    | Server normalization added; still not enough                      |
| 03  | `03-fixed-openidea-main-java-analyzer.mp4` | this branch | main          | Only the client-side fix; still not enough                        |
| 04  | `04-fixed-both-final.mp4`                  | this branch | fixed         | `HashMap<Object, Object> map = new HashMap<>();`, caret after `;` |

The fix requires **both** sides: the client recognizes the server's stable
`refactor.extract.*` kinds regardless of localized titles, and the server
normalizes bare type parameters to `Object`. The final clip also shows the
in-place rename producing the declared name (`map`, not a type argument) and
the caret landing past the semicolon.
