---
title: Lean Programming Language
bookmark: https://lean-lang.org/
author:
created: 2026-10-01
summary: Lean is an open-source programming language and proof assistant that enables correct, maintainable, and formally verified code.
tags:
  - dev
  - compsci
  - ai
  - formal-methods
---
Lean is an open-source programming language and proof assistant that enables correct, maintainable, and formally verified code
Lean lets you write precise, verifiable code and formal proofs. 

- see [Formal Methods](Formal%20Methods)

## Maths example
```ruby
/-- A prime is a number larger than 1 with only trivial divisors -/
def IsPrime (n : Nat) := 1 < n ∧ ∀ k, 1 < k → k < n → ¬ k ∣ n

/-- Every number larger than 1 has a prime factor -/
theorem exists_prime_factor :
    ∀ n, 1 < n → ∃ k, IsPrime k ∧ k ∣ n := by
  intro n h1
  -- Either `n` is prime...
  by_cases hprime : IsPrime n
  · grind [Nat.dvd_refl]
  -- ... or it has a non-trivial divisor with a prime factor
  · obtain ⟨k, _⟩ : ∃ k, 1 < k ∧ k < n ∧ k ∣ n := by
      simp_all [IsPrime]
    obtain ⟨p, _, _⟩ := exists_prime_factor k (by grind)
    grind [Nat.dvd_trans]

/-- The factorial, defined recursively, with custom notation -/
def factorial : Nat → Nat
  | 0 => 1
  | n+1 => (n + 1) * factorial n
notation:10000 n "!" => factorial n

/-- The factorial is always positive -/
theorem factorial_pos : ∀ n, 0 < n ! := by
  intro n; induction n <;> grind [factorial]

/-- ... and divided by its constituent factors -/
theorem dvd_factorial : ∀ n, ∀ k ≤ n, 0 < k → k ∣ n ! := by
  intro n; induction n <;>
    grind [Nat.dvd_mul_right, Nat.dvd_mul_left_of_dvd, factorial]

/-- We show that we find arbitrary large (and thus infinitely
many) prime numbers, by picking an arbitrary number `n`
and showing that `n! + 1` has a prime factor larger than `n`
-/
theorem InfinitudeOfPrimes : ∀ n, ∃ p > n, IsPrime p := by
  intro n
  have : 1 < n ! + 1 := by grind [factorial_pos]
  obtain ⟨p, hp, _⟩ := exists_prime_factor (n ! + 1) this
  suffices ¬p ≤ n by grind
  intro (_ : p ≤ n)
  have : 1 < p := hp.1
  have : p ∣ n ! := dvd_factorial n p ‹p ≤ n› (by grind)
  have := Nat.dvd_sub ‹p ∣ n ! + 1› ‹p ∣ n !›
  grind [Nat.add_sub_cancel_left, Nat.dvd_one]
```


## Program Verification example
```ruby
/-- Every a[m] is proven in bounds at compile time
Recursing on `m` instead of `m + 1` loops forever, so Lean would reject it
-/
def bsearch (a : Array UInt64) (x : UInt64) (lo hi : Nat)
    (h : hi ≤ a.size) : Option Nat :=
  if _ : lo < hi then
    let m := lo + (hi - lo) / 2
    if a[m] < x then bsearch a x (m + 1) hi h
    else if x < a[m] then bsearch a x lo m (by lia)
    else some m
  else none
termination_by hi - lo

/-- On sorted input, `none` means x really is absent:
no off-by-one can skip over it
-/
theorem bsearch_none (a : Array UInt64) (x lo hi h)
    (sorted : a.toList.Pairwise (· ≤ ·))
    (hn : bsearch a x lo hi h = none) :
    ∀ i (_ : lo ≤ i) (_ : i < hi), a[i] ≠ x := by
  fun_induction bsearch <;>
    grind [List.pairwise_iff_getElem]
```