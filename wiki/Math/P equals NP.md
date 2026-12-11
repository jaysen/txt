---
tags:
  - theory
  - compsci
  - math
category:
  - CompSci
  - Math
---

## Explanation
- P = NP means: 
	- All problems that can be checked in polynomial time (NP problems), can be solved in polynomial time (P problems)

## Concepts
- **Polynomial Time**: n^k
	- where k is a constant that doesn't depend on n
	- grows at some constant exponent
- **Exponential Time**:  x^n
	- where x is a constant greater than 1
	- grows much faster than polynomial for increasing values of n
	- even if k is very large, at some value of a growing n, exponential-time will overtake poly-time
- **Polynomial Time Problems**: ***O(n^k)*** 
- **Exponential Time Problems**: ***O(x^n)*** 
- **P**: Problems that can be ***solved*** in polynomial time 
- **NP**: Problems that can be ***verified*** in polynomial time - decision problems where a **yes** answer can be certified in poly-time
- **NP-complete**:  ...