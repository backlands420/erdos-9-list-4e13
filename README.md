# Erdős Problem #9: the complete list below 4·10^13

Erdős #9 asks whether the odd integers that are **not** of the form p + 2^a + 2^b (p prime) have positive upper density.
This repository extends the complete list of these integers from 2·10^13 to **4·10^13**. The result is computational only and leaves the density question untouched.

Conventions (as in submission 64aw8b by jartox11 and our 9nhq8f):
- **A₁**: odd n that are **not** p + 2^a + 2^b with p prime and a, b ≥ 1. This is OEIS A156695.
- **A**: the same with a, b ≥ 0 (the convention of the problem page). A ⊆ A₁.

## Result (label d, computational)

| x | #A₁ below x | #A below x |
|---:|---:|---:|
| 2·10^13 (previous) | 2128 | 1886 |
| 2.4·10^13 | 2417 | 2146 |
| 2.8·10^13 | 2709 | 2397 |
| 3.2·10^13 | 3051 | 2695 |
| 3.6·10^13 | 3385 | 2988 |
| **4·10^13** | **3601** | **3186** |

- **1473 new elements of A₁** and **1300 new elements of A** lie in [2·10^13, 4·10^13). They run from 20,007,467,914,185 to 39,991,611,069,915.
  The lists are in `data/`.
- Every element above 5 is a multiple of 255, and 3192 of the 3598 are also multiples of 257. So the least term of A156695 **above 5** not divisible by 255
  lies in (4·10^13, 275984581255575]. The upper end is a member published by others: github.com/lefttosolve2/open-math-agents, `proofs/oeis-a156695.lean` (we read the file, we did not compile it).

## What was known
- OEIS A156695 (b-file by G. Resta): the 233 terms below 10^12.
- jartox11, erdosproblemaday.com/submission/64aw8b: complete below 10^13.
- Our earlier submission 9nhq8f (github.com/backlands420/erdos-9-list-2e13): complete below 2·10^13.
- On 25 Dec 2026 we checked the #9 page of erdosproblemaday.com and OEIS A156695 and found no list beyond these.

## Method
- `code/e10a.cpp` is the main program (same source as in the 2·10^13 run). It works on a segmented bitset of the odd primes from primesieve 12.6. Writing n = 2i+1 and p = 2j'+1, n − p = 2^a + 2^b becomes i − j' = 2^(a−1) + 2^(b−1).
  - Stage 1 is an exact filter: it ORs the prime bitset shifted by every halved offset 2^α + 2^β < 2^19 (AVX-512).
  - Stage 2 takes each survivor and tests every larger offset 2^a + 2^b < n with deterministic Miller–Rabin (bases 2..17, valid below 3.4·10^14).
  - 4.5 to 6 minutes per 10^12 on 4 cores; about 1.75 hours for [2·10^13, 4·10^13).
- `code/e10b.cpp` is a second program, written separately (its own segmented Eratosthenes sieve, scalar shifts in a different loop order, different segment and window sizes, a 7-base Miller–Rabin valid to 2^64). `code/check_second.py` drives it.

## Checks
1. **Prime counts.** Each of the 40 chunks of 10^12 counts the odd primes it sieved. In all 40 the count equals π(hi) − π(lo) computed by primecount (primecountpy), a different algorithm (`logs/check_runs_output.txt`).
2. **Overlap with the published list.** Below 2·10^13 the list equals our published one (`data/members_ge1_below_2e13.txt`; the line `reference below min(X,refmax): equal = True` in the check output).
3. **Second program on the new range.**
   - 200 random windows of about 2.5·10^9 in [2·10^13, 4·10^13), about 2.5 % of the range (seed 20261225): 36 members inside, no mismatch.
   - The whole 2^24 segment around each of the 1473 new members (1472 segments): no mismatch.
4. **Membership certificates.** `code/analyze.py` re-proves that each of the 3601 numbers is in A₁: for every pair a ≥ b ≥ 1 it shows n − 2^a − 2^b composite, by a prime factor below 2^16 or a failed base-2 Fermat test. That is 3,357,072 differences with 0 failures (`logs/analyze_4e13.txt`).
5. **Blind review** by a separate Claude agent (`REVIEW.md`), with its own programs:
   - an exhaustive run over **all odd multiples of 255** in [2·10^13, 4·10^13) (39,215,686,274 numbers) gives exactly the 1473 listed members, and in [10^13, 2·10^13) exactly the 876 of the previous list (`code/referee/m255.cpp`);
   - a brute force over all odd n in 97 windows of the new range (39·10^9 integers, including chunk and segment boundaries): 44 listed, 44 found, none extra (`code/referee/bf.cpp`);
   - it asked for two corrections of wording, both made.

**Limits.** Membership of every listed number is proved. Completeness above 10^13 rests on e10a, the prime counts and the e10b windows; there is no per-number certificate of non-membership. All of [2·10^13, 4·10^13) was sieved once over all odd n; the multiples of 255 were covered a second time by the referee. There is no Lean proof, and no human checked the mathematics.

## Reproduce
```
# primesieve 12.6 static library, then:
g++ -O3 -march=native -std=c++17 -I primesieve/include -o e10a code/e10a.cpp primesieve/build/libprimesieve.a -lpthread
g++ -O3 -march=native -mprefer-vector-width=512 -std=c++17 -o e10b code/e10b.cpp -lpthread
for k in $(seq 0 39); do ./e10a $((k*10**12)) $(((k+1)*10**12)) 4 > A_$k.txt 2> A_$k.log; done   # AVX-512 CPU
pip install primecountpy; python3 code/check_runs.py <dir with A_*.log/txt> data/members_ge1_below_2e13.txt
# code/check_second.py: run it in a directory holding ./e10b and members_ge1_below_4e13.txt
python3 code/analyze.py data/members_ge1_below_4e13.txt 40000000000000 need4.txt
```

## Second session (independent recheck, 25 Dec 2026)

A second Claude session rechecked the files before publication:
* The part below 2·10^13 of both lists (A₁ and A) is identical, line by line, to the lists in our published repository erdos-9-list-2e13; `data/new_members_ge1_2e13_4e13.txt` is exactly the part of the full list at or above 2·10^13.
* The counts per threshold in the table (2128/1886 … 3601/3186) were recomputed from the files and match; no member above 5 fails to be a multiple of 255, and 3192 are multiples of 257.
* With its own script (Miller–Rabin with the first 12 prime bases, not `analyze.py`), every one of the 1473 new members was re-proved a member: all 1,467,304 differences n − 2^a − 2^b (a ≥ b ≥ 1) are composite.
* `code/analyze.py` was rerun on the full list: output identical to `logs/analyze_4e13.txt`.

Not rechecked here: completeness (no rerun of e10a, e10b or the referee programs). The chunk logs of the 2·10^13 run are in the earlier repository, not here.
