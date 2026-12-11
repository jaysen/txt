---
category:
  - Math
tags:
  - math
  - theory
---
- [Prime numbers](Prime%20numbers.md)
	- [Distribution of Primes](Prime%20numbers.md#Distribution%20of%20Primes)
- [Riemann hypothesis](Riemann%20hypothesis.md)

# The Prime Number Theorem

- The Prime Number Theorem gives an estimate of how many [Prime numbers](Prime%20numbers.md) exist below a given number x
- **The rule:** Larger numbers contain fewer [Prime numbers](Prime%20numbers.md) per group of integers.
- **The formula:** Divide x by the natural logarithm of x 
	- x (ln⁡(x) to estimate the total quantity of [Prime numbers](Prime%20numbers.md) up to x
	- $\pi(x) \sim \frac{x}{\ln(x)}$
- **The accuracy:** As $x$ becomes very large, this estimate moves closer to the actual quantity.


## 1. Definition
* **Core Statement:** Describes the asymptotic distribution of prime numbers among positive integers.
* **Formula:** $\pi(x) \sim \frac{x}{\ln(x)}$ as $x \to \infty$, where $\pi(x)$ is the prime-counting function (the number of primes $\le x$).
* **Meaning:** The ratio $\frac{\pi(x)}{x / \ln(x)}$ approaches $1$ as $x$ grows infinitely large.

## 2. Key Interpretations & Equivalent Forms
* **Prime Density:** Near a large number $x$, the probability that a randomly chosen integer is prime is roughly $\frac{1}{\ln(x)}$.
* **Logarithmic Integral:** $\pi(x) \sim \operatorname{Li}(x) = \int_2^x \frac{dt}{\ln t}$, which provides a tighter approximation than $\frac{x}{\ln(x)}$.
* **Size of the $n$-th Prime:** The $n$-th prime number satisfies $p_n \sim n \ln(n)$.

## 3. Numerical Examples
* **$x = 1,000$:**
  * Exact primes $\pi(1,000)$: $168$
  * Approximation $\frac{1,000}{\ln(1,000)}$: $\approx 145$
* **$x = 100,000$:**
  * Exact primes $\pi(100,000)$: $9,592$
  * Approximation $\frac{100,000}{\ln(100,000)}$: $\approx 8,686$

## 4. Historical Timeline
* **Late 1700s (Conjecture):** Independently conjectured by Adrien-Marie Legendre and Carl Friedrich Gauss.
* **1859 (Riemann's Contribution):** Bernhard Riemann connected prime distribution to the zeros of the Riemann zeta function.
* **1896 (First Proofs):** Independently proved by Jacques Hadamard and Charles de la Vallée Poussin using complex analysis.
* **1949 (Elementary Proofs):** Atle Selberg and Paul Erdős discovered proofs that avoided complex analysis.