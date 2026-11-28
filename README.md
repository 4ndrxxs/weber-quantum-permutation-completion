# Weber’s quantum permutation completion problem

Can commuting projections prescribed in a finite square have a quantum permutation completion but no commuting completion on the same Hilbert space, as asked in Weber’s Problem 3.6?

## Theorem

A quantum completion exists exactly when a commuting completion exists, in any Hilbert space dimension. Uniqueness among commuting completions is also equivalent to uniqueness among all completions.

## Proof

The main Lean files are listed in reading order.

- [Quantum.WeberCompletion](Quantum/WeberCompletion.lean)
- [Quantum.WeberUniqueness](Quantum/WeberUniqueness.lean)

## Reproduce

Install the Lean toolchain specified in this repository, then run these commands at the repository root.

~~~sh
lake exe cache get
lake build
lake env leanchecker -v Result
~~~

The default build imports the proof entry points. The umbrella module also prints the axiom dependencies of the named results. [Result.lean](Result.lean)

## Sources

- [Reference 1](https://link.springer.com/article/10.1007/s11785-023-01335-x#Sec13)

The proof sources retain their original paths and contents from the [public research archive](https://github.com/4ndrxxs/formal-combinatorics/tree/1024b8d59eca29300691c87cb92c1c1fa51940c6).
