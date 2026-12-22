# Bounds on a sixth unitary perfect number · Erdős #1052

[Paper](Erdos_1052_Unitary_Perfect_Numbers.pdf) · [LaTeX](Erdos_1052_Unitary_Perfect_Numbers.tex) · [Detailed instructions](REPRODUCTION.md) · [Research index](https://github.com/laurits-rognerud/math-research-index)

**AI-generated research draft.** No independent human review is documented. The original manuscript and supporting files are reproduced unchanged from the linked public collection.

## What the checks cover

The programs search finite ranges. A bound on an individual prime-power component differs from a bound on the whole number. The arguments for exhaustiveness, pruning and primality need independent review. Finiteness remains open.

## Run the checks

Python 3.12 with NumPy and SymPy, a C++17 compiler and sha256sum. The sieve creates about 320 MiB. See [REPRODUCTION.md](REPRODUCTION.md) for auxiliary runs. Use the repository root and leave assertions enabled.

```sh
python3 check_total_size.py 10^75
python3 check_factor_counts.py
g++ -O3 -std=c++17 make_sieve.cpp -o make_sieve
./make_sieve 64000000 cache64
sha256sum -c sieve_hashes.sha256
python3 check_eleven.py 11
```

## Provenance

The original [collection and revision](https://github.com/laurits-rognerud/bala-apery-supercongruences/tree/06a6059e91fe643105131861efcea2aa65d21e9e/unitary-perfect) preserves the posting history from 29 November 2026. This extraction carries no new priority claim. The [original terms](https://github.com/laurits-rognerud/bala-apery-supercongruences/blob/06a6059e91fe643105131861efcea2aa65d21e9e/README.md#license) specify CC BY 4.0 for text and MIT for code.
