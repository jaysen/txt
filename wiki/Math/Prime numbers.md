---
aliases:
  - Prime number
tags:
  - math
---
[Prime number theorem](Prime%20number%20theorem.md)
[Riemann hypothesis](Riemann%20hypothesis.md)


## Calculating - the Sieve of Eratosthenes
```python
def sieve_of_eratosthenes(n: int) -> list[int]:
    """
    Generates all prime numbers up to a specified limit n 
    using the Sieve of Eratosthenes algorithm.
    """
    if n < 2:
        return []

    # Initialize a boolean list representing "is_prime" for numbers 0 to n
    # Initially, assume all numbers from 2 onwards are prime
    prime_flags = [True] * (n + 1)
    prime_flags[0] = prime_flags[1] = False

    # Only check numbers up to the square root of n
    for i in range(2, int(n**0.5) + 1):
        if prime_flags[i]:
            # Mark all multiples of i starting from i*i as composite
            for j in range(i * i, n + 1, i):
                prime_flags[j] = False

    # Filter out and collect all numbers that remained True
    return [num for num, is_prime in enumerate(prime_flags) if is_prime]

# Example usage:
# print(sieve_of_eratosthenes(30))
# Output: [2, 3, 5, 7, 11, 13, 17, 19, 23, 29]

```

## Distribution of Primes
- from the [Riemann hypothesis](Riemann%20hypothesis.md):
	- ***RH says that while you can't predict where they'll turn up in the number line, they'll do so in an orderly fashion. It won't be completely random.***
	- RH says primes are as **regularly distributed as the density 1/log x allows**, with **fluctuations no larger than square-root size.** 
		- The fluctuations themselves are a precise, deterministic pattern encoded by the zeta zeros.
	- Primes thin out by a precise law, and RH says their deviations from that law are as small as pure randomness allows, never larger.

### breakdown
- **Distribution:** Primes thin out smoothly as numbers grow, but never run out. Locally they are uneven: some clusters (like 11 and 13), some long gaps.
- **Randomness:** Up close, the next prime is hard to predict. It behaves like a coin flip whose odds slowly shrink (about 1 in log n). Primes are not truly random, though. Every one is fixed by the rules of multiplication.
- **Pattern:** Primes are what survives after multiples of smaller numbers are crossed out. This leaves structure: apart from 2 and 3, every prime sits next to a multiple of 6, and clusters of certain shapes are expected to keep appearing.
- **Statistics:** If the Riemann Hypothesis is true, the prime count stays within about √x of the smooth curve. That is the size of drift you'd expect from a fair coin-flip process. Long droughts still happen: gaps of any length provably exist.
- **Average:** Over large ranges, the number of primes tracks a smooth logarithmic curve very closely. That much is proven. The [Riemann hypothesis](Riemann%20hypothesis.md) would say how closely.