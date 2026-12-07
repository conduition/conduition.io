---
title: My GPU Found a New Generic Security Formula for SPHINCS
date: 2026-12-08
category: cryptography
description: Was not expecting that to pop out.
mathjax: true
---

*Disclaimer: This article assumes some knowledge of SPHINCS+ and hash-based signatures in general. For background see [my prior survey of hash-based signatures.](/cryptography/quantum-hbs/)*

In November, I was working on a pull request for the [SHRINCS BIP](https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md). Specifically, I was trying to [generalize the parameter-set-dependent metadata](https://github.com/SHRINCS/shrincs-bip/pull/85) that is templated into the BIP, so that it would support comparison with other parameter sets.

Being a little behind the times, I only very recently started using AI coding agents. I don't use them for highly sensitive code like the SHRINCS spec, but in this case I needed an experimental brute-force trial of my generalized code across a wide swath of SPHINCS parameter sets, to make sure it held up under strain, driven using a CLI tool: A perfect one-off fire-and-forget task for a clanker.

Being as paranoid as I am, and abhorring the idea of giving Dario, Sam or the CCP remote shell access to my PC, I use local AI only. So I loaded up my favorite model (Ornith-1.5) and tasked it.

> Please implement a parameter set exploration CLI tool leveraging impl/meta. Features:
>
> - List all parameter sets that satisfy certain criteria
> - Default stateless criteria:
>   - At most the same signing/verify/keygen cost as SLH-DSA
> - default stateful criteria: roughly equal worst-case compressions-per-byte compared to stateless
> - customizable sort order
> - outputs sorted by stateless signature size by default
> - print param sets neatly using the builtin str methods on the parameter set classes, with tidy summaries of their performance metrics.

## The Wall

After a few back-and-forth cycles of bug reporting and fixes, I had a working tool which swept my code across parameter sets, and it even had a pretty lil progress bar. But it was really slow. My code hit a certain SPHINCS parameter set, and the progress bar froze there. I reported as much to my clanker without much thought.

> OK now i see the progress bar, but it freezes at 3.8%.

The bot realized what I hadn't bothered to consider:  Some SPHINCS parameter sets are _really hard_ to compute security levels for.

> Let me measure whether it's truly stuck or just slow at that point...

And indeed it was just slow. I did not realize at the time, but [the `compute_sigma` function](https://github.com/SHRINCS/shrincs-bip/blob/626dcbbcac3ff404e58e227fd7fb6957b78272bf/impl/meta/stateless_params.py#L98-L107) was the culprit.

```py
# Pr[exactly r sigs hit the leaf targeted by this forgery attempt]
def qhitprob(leaves, qs, r):
  p = 1 / Decimal(leaves)
  return comb(qs, r) * p**r * (1 - p)**(qs - r)

# Pr[FORS forgery given that exactly r sigs hit the leaf] = (1-(1-1/(2^a))^r)^k
def forgeryprob(a, r, k):
  if k == 1: return 1 - (1 - 1 / Decimal(2**a))**r
  return forgeryprob(a, r, 1) * forgeryprob(a, r, k-1)

def sigmalimit(tsec):
  return 1 / Decimal(2**tsec)

def donelimit(tsec):
  return 1 - sigmalimit(tsec) / Decimal(2**20)

def compute_sigma(leaves, a, k, sigs, tsec):
  sigma = 0
  done = qhitprob(leaves, sigs, 0)
  for r in range(1, sigs):
    t = qhitprob(leaves, sigs, r)
    sigma += t * forgeryprob(a, r, k)
    done += t
    if done >= donelimit(tsec): break
  return sigma
```

This function implements a formula to compute the so-called _generic security_ of SPHINCS.

$$ \sigma = \sum_{\gamma=1}^{q_s} \left( 1 - \left( 1 - \frac{1}{2^a} \right)^\gamma \right)^k \binom{q_s}{\gamma} \left( 1 - \frac{1}{2^h} \right)^{q_s - \gamma} \left( \frac{1}{2^h} \right)^\gamma $$

Where:

- $q_s$ is the max number of SPHINCS+ signatures issued by a key
- $h$ is the height of the SPHINCS+ hypertree
- $a$ is the height of each merkle tree in the FORS few-time signature subscheme
- $k$ is the number of FORS merkle trees

This magic number $\sigma$ ("sigma") is the probability of an attacker succeeding at a single attempt to forge a SPHINCS+ signature, assuming the message hash function is treated like a random keyed function (i.e. how an idealized hash function in the land of fairies and unicorns would behave). We typically want $\sigma$ to be _tiny:_ $2^{-128}$ or less, so that the attacker needs to do (on average) a stupendous amount of work to succeed in a forgery. The formula to compute $\sigma$ came from the [SPHINCS+ paper](https://sphincs.org/data/sphincs+-paper.pdf), as did my code which was adapted from the SPHINCS+ authors' supplemental parameter-set exploration script, written in [SageMath](https://www.sagemath.org/).

The generic security level of SPHINCS+ is the critical parameter used to filter parameter sets. If a SPHINCS+ parameter set isn't secure under an idealized hash function, it'll never be secure in the messy real world, so you ought to discard it and move on to explore other candidates. So naturally, being able to compute $\sigma$ quickly and efficiently for any parameter set is important.

If you look closer at the formula, you'll see it's a sum over $q_s$ terms. For the parameter sets we are interested in for real-world cryptography, $q_s$ is typically very large. For SHRINCS we use $q_s = 2^{40}$. For NIST parameter sets $q_s = 2^{64}$! So naturally computing a sum over so many terms is impractical. Thankfully because of the way the numbers shake out, the first terms in the sum carry most of the probability weight, and the rest slowly decay to near zero. So it suffices to _approximate_ $\sigma$ by summing terms until the contributions of additional terms decays below some negligible threshold. This is what my code did.

The problem was: **For some parameter sets, the terms in the sum don't decay that quickly at all.** This means either the approximation will have a significant error, or else the loop simply won't exit in a timely manner. Some examples of such problematic parameter sets.

Some examples include:

| Parameter Set | Behavior |
|:-:|-|
| `h=64 a=7 k=180 sigs=2**64 tsec=128` | Significant error (not an accurate approximation) |
| `h=43 a=8 k=2 sigs=2**64 tsec=128` | Very slow (30+ seconds) to compute |

My parameter search tool was sweeping this code over a wide range of parameter sets, hitting some of these problematic p-sets.

At the time I had not clued into any of these subtleties. I merely knew that the CLI tool I needed wasn't working.

> slow/stuck same thing to me. just fix it.

Little did I know the enormous task I just gave the agent.

## The Fix

About 12 minutes after I typed my last prompt, the clanker rewrote `compute_sigma`:

```py
def compute_sigma(leaves, a, k, sigs, tsec):
  q = Decimal(1) / Decimal(2)**a
  one = Decimal(1)
  sigma = Decimal(0)
  for j in range(k + 1):
    t = (one - q)**j
    pgf = (one - (one - t) / Decimal(leaves))**sigs
    sigma += comb(k, j) * ((-1)**j) * pgf
  return sigma
```

...and came back to me with this gem of a reply.

> Fixed. The bar now flies through at \~22k/s (265k candidates in 12s), well past the old 3.8% freeze, and the whole default search finishes in \~20s.
>  \
> **Root cause:** `compute_sigma` summed the forgery probability over the hit-count `r` from 0 up to the distribution's mean μ = `qs/leaves`. For the small trees in your widened search range under the `2**40` budget, μ is millions, so each such candidate spent seconds in `sigma` — and there are thousands of them. The bar looked frozen at \~3.8% because that's where the first of these slow candidates began. `--no-default-criteria` skipped `sigma` entirely, which is why it was fast.
> \
> **Fix:** I replaced the O(μ) summation with the closed form obtained from the binomial probability generating function:
>
> $$ \sigma = \sum_{i=0}^k \binom{k}{i} (-1)^i \cdot \left(1 - \frac{1 - \left( 1 - \frac{1}{2^a} \right)^i}{2^h} \right)^{q_s} $$
>
> \
> This is mathematically identical but only has `k+1` terms, so its cost no longer depends on μ. I verified equivalence: secure sets match to the digit (reference `h=45,a=13` → `6.230748874885931e-40`, unchanged), and the differences only appear for clearly-insecure cases where the exact magnitude is irrelevant to the pass/fail decision.
> \
> The `sigma` security filter still works correctly (6978 valid pairs, reference set on top); it's just instant now.

It took a solid few minutes, and a few differential tests, for me to realize what had just happened.

The agent had traced the source of the slowdown to `compute_sigma`, but rather than taking the lazy option and _ignoring_ the problematic parameter sets, it **derived a whole new equivalent representation for the SPHINCS generic security formula** that required much fewer summation terms - $k$ is typically in the range of 10 to 30, so $k$ terms is totally manageable. It then implemented that formula to compute $\sigma$.

Examining its reasoning trace, I could see it considered (many times) the option to just ignore the annoying parameter sets.

> Given the complexity, and that the user just wants it to not hang, I think the pragmatic and correct fix is: **add a guard that recognizes when a parameter set is degenerate (μ too large for the tree to be viable) and rejects it quickly, AND/OR tighten the default search space.**

But then right afterwards, it made a breakthrough.

> OK so the fundamental issue: for high μ, the loop is O(μ) whether the set is secure or insecure, because qhitprob is negligible until r\~μ.
> \
> The ONLY way to make this fast: don't iterate r from 0 to μ.
> \
> Insight: `sigma = Σ_r qhitprob(leaves,qs,r) * forgeryprob(a,r,k)`. This is `E[forgeryprob(A, X, k)]` where `X ~ Binomial(qs, 1/leaves)`.
> \
> `forgeryprob(a,r,k) = [1 - (1-2^-a)^r]^k`.
> \
> We can compute `E[[1-(1-2^-a)^X]^k]` via the probability generating function or binomial expansion! Expand `[1-(1-2^-a)^X]^k = Σ_j C(k,j) (-1)^j (1-2^-a)^{jX}`. Then `E[(1-2^-a)^{jX}] = PGF of X at z=(1-2^-a)^j = (1 - 1/leaves + (1/leaves)*(1-2^-a)^j)^qs = (1 - (1-(1-2^-a)^j)/leaves)^qs`.
> \
> So `sigma = Σ_{j=0}^{k} C(k,j) (-1)^j * (1 - (1-(1-2^-a)^j)/leaves)^qs`.
> \
> This is a CLOSED-FORM (k+1 terms)! No loop over r! This is the standard SPHINCS+ sigma computation shortcut.

I did some searching of the literature, and reached out to some smart people, including one of the authors of SPHINCS+. I found no indication that the clanker's formula had originated or even existed anywhere, other than on my hard drive.

I spent the next few days interrogating the model, double-checking its work, confirming the result empirically, and digesting its derivation into a form I could understand. It was real. It was a closed-form, exact, analytical solution for $\sigma$ which required only a small number of terms to compute precisely. No approximations, no huge loops with conditional breaks.

Hilariously, the bot seemed to think this was _"the standard SPHINCS+ sigma computation shortcut"_ despite having found a completely novel formula. Had I not known to check the literature, I would've been vaguely pleased that my agent fixed a bug, and lazily glossed over this discovery.

Instead, I pressed it to generalize.

## Generalization

SPHINCS+ uses Forest of Random Subsets (FORS) as its few-time signature (FTS) scheme. FORS is cool and all, but these days there are many new few-time signature schemes such as [PORS+FP](https://eprint.iacr.org/2025/2069), [BPORS+FP](https://eprint.iacr.org/2026/1328), [BGS-CC](https://eprint.iacr.org/2026/2502), [layered-ring signatures](https://github.com/bramcohen/layered-ring-hash-signatures/blob/main/paper/ring-fts.pdf), and the many AI-generated contributions to [the shrincspl.us autoresearch competition](https://www.yukon.org/shrincspl-us). Most are intended to improve on FORS in speed, size, or both.

Wouldn't it be nice if we had a fast general formula that we could apply to a SPHINCS instance where FORS has been replaced with some newer, faster, smaller FTS scheme? Technically this is already possible today by modifying the canonical formula, but just as with FORS we can at best approximate $\sigma$, and for some parameter sets the approximation does not converge quickly enough to be both accurate and fast.

So I tasked the same model with generalizing, and surprisingly, it found a way.

Turns out, all we need is an FTS scheme $F$ whose forgery probability is a function of the number of released signatures which can be expressed as an _exponential polynomial_

$$ g(\gamma) := \sum_{i=1}^M f_i(\gamma) \cdot z_i^\gamma $$

...where $\\{f_1, f_2, ..., f_M\\}$ are real polynomials, and $\\{z_1, z_2, ..., z_M\\}$ are real numbers. Rewrite each $d_i$-degree polynomial $f_i$ in _binomial coefficient basis:_

$$ f_i(\gamma) := \sum_{j=0}^{d_i} c_{i, j} \binom{\gamma}{j} $$

<details><summary>What is this?</summary>

Any degree-$d$ polynomial in standard form $f(x) = \sum_{i=0}^d a_i x^i$ can be rewritten in a binomial basis, as $$f(x) = \sum_{i=0}^d \binom{x}{i} i! \sum_{j=i}^d a_j \cdot S(j, i)$$ where $S(j, i)$ denotes [Stirling numbers of the second kind](https://en.wikipedia.org/wiki/Stirling_numbers_of_the_second_kind).

</details>

Let $p = 2^{-h}$ for convenience.

We can pull out the exponential bases $\\{z_1, z_2, ..., z_M\\}$ and the coefficients $\\{c_{i, 0}, c_{i, 1}, ..., c_{i, d_i}\\}$ to construct a general formula for the forgery probability of SPHINCS using this signature scheme $F$. Write the resulting generic forgery probability as:

$$ \sigma_F \le \sum_{i = 1}^M \sum_{j=0}^{d_i} c_{i, j} (p z_i)^j \binom{q_s}{j} \left(1 - p + p z_i \right)^{q_s - j} $$

This sum has only $\sum_{i=1}^M (\min(d_i, q_s) + 1)$ terms, so as long as the degrees of all the constituent polynomials $\\{f_1, f_2, ... f_M\\}$ are small, the sum is efficiently computable.

If you plug the FORS forgery formula into this generalization, out flies the $k+1$-term formula that my clanker derived earlier! You can do the same for PORS+FP, and probably for many other novel FTS schemes as well, as long as their forgery probability can be expressed as an exponential polynomial.

## Proving It

These formulas may work empirically, but what if they fail on weird edgecases? The original approximation algorithm certainly did. I would like to have firm proof that the FORS formula and especially the general formula are unequivocally identical to the canonical $\sigma$ formula from the SPHINCS+ authors.

I went about this in two ways:

1. [**A human-readable paper,** available on Github](https://github.com/conduition/sphincs-security-formula-note/blob/main/spx_sec_formula.pdf). This was handwritten by yours truly, guaranteed zero AI slop. The paper walks through the derivation step-by-step, unlike my clanker who seems prone to impressive but confusing leaps of logic without rigor. Writing this paper was how I came to understand the formulas. I appended a description of how one could've discovered the FORS formula from scratch, using a combinatorial perspective.

2. [**A machine-checked proof in Lean 4,** also on Github](https://github.com/conduition/sphincs-security-formula-note/blob/main/lean/SphincsProof/Theorem.lean). For those not familiar, [Lean](https://lean-lang.org/) is a formally verifiable programming language which uses type theory to let you prove statements about code. It can be used to prove mathematical theorems. As long as you can express a theorem correctly in Lean, any proof of the theorem can be checked by the compiler. I wrote two theorems: one for the general formula, and one for the FORS formula. My clanker wrote Lean proofs for both of them. If you can read and understand the theorems, then you can run the Lean compiler against the proofs and know for sure either that the proofs exploit a bug in Lean's compiler, or much more likely, that the proof is correct.

As a bonus, I also [wrote a small script](https://github.com/conduition/sphincs-security-formula-note/blob/main/compare.py) which compares the performance and accuracy of my the new formula against the canonical SPHINCS+ authors' formula, and a second approximation by [Fluhrer and Dang](https://eprint.iacr.org/2024/018).

## Conclusion

While this result isn't earth-shattering by any means, it was an interesting curiosity for me to witness firsthand that even a small local model is capable of seeing things that many expert humans overlooked. If you use AI coding agents, remember to actually _read_ the code they produce. Not only will it help you find bugs and bad patterns early, it also may reveal some fun new discoveries.
