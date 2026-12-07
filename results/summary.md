# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.11 | 0.07 | 1.00 | 947 | 15714 | live |
| base-tool-few | tool | few | 0.28 | 0.25 | 1.00 | 1917 | 14207 | live |
| base-sql-few | sql | few | 0.28 | 0.17 | 0.67 | 471 | 1816 | live |
| adapted-tool-zero | tool | zero | 0.97 | 0.93 | 1.00 | 1053 | 3453 | live |
| adapted-sql-few | sql | few | 0.30 | 0.15 | 0.91 | 471 | 1696 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.25,
  "adapted": 0.9333
 },
 "tokens_per_solved": {
  "base_best": 14207,
  "adapted": 3453
 },
 "regression": {
  "contract": "sql",
  "base": 0.1667,
  "adapted": 0.15,
  "delta": -0.0167
 }
}
```
