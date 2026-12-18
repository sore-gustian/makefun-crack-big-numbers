# Batch-GCD Pollard-Brent

A pure-Python factorer for batches of up to 128 integers below 2^62,
built to spend its time only where the hard numbers actually are.

Entry for the make.fun bounty: https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb

[![make.fun · u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)
[![rank](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/sore-gustian/makefun-crack-big-numbers/rank.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)
[![reward](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/sore-gustian/makefun-crack-big-numbers/reward.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)

Run `python3 main.py`; it reads the one file in `/input` and writes
the matching `.out` file in `/output`, one line of prime factors per
input number, in non-decreasing order.

Most numbers in a batch are easy, so the program refuses to pay for
them like they are hard. One gcd against the product of all odd
primes up to 2000 decides whether trial division is worth doing at
all, deterministic Miller-Rabin bases settle primality exactly below
2^64 (pseudoprimes included), and squares and cubes are peeled off
before Pollard-Brent starts. What is left for rho is only the few
genuinely hard semiprimes, and there Brent's cycle search batches
256 steps behind each gcd. Duplicate inputs answer from cache.
