# Budget sensitivity worksheet

All values are hypothetical. The model assumes the $500 reduction removes three qualified leads from Paid Social. The remaining $3,500 retains 21. Existing Search spend retains 48. Only the efficiency of the additional Search spend varies.

| Incremental Search cost per qualified lead | Additional qualified leads | Combined qualified leads | Blended cost |
|---:|---:|---:|---:|
| $100 | 5 | 74 | $135.14 |
| $125 | 4 | 73 | $136.99 |
| $166.67 (rounded) | 3 | 72 | $138.89 |
| $250 | 2 | 71 | $140.85 |

To reproduce in Excel, enter the incremental cost in A2. Use `=500/A2` in B2, `=48+21+B2` in C2 and `=10000/C2` in D2. For exact break-even, enter `=500/3` in A2. Format costs to two decimals after calculation.

[Back to the decision](README.md)
