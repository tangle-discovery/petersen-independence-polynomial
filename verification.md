# gp-parity construction verification

Recorded check of `construction.json` with the external verifier.
Command: `python3 checker.py --claim construction.json`, then `verifier.evaluate(construction)`.

```
stdout: 1
stderr: {"check": "gp-parity", "coefficients": [1, 14, 70, 154, 147, 49], "decided": 1, "degree": 5, "direction": "only-if", "distinctRealRoots": 5, "field": "generalized-petersen", "instance": "parity", "k": 3, "kEven": false, "n": 7, "realRooted": true, "squarefreeDegree": 5, "verdict": "verified"}
exit code: 0
verifier.evaluate(construction): 1
```
