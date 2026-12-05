# XPv4 D=128 on the sonar / SRP-PHAT lifting

**Steered-response-power source localization over 2^20 candidate positions at
D = 128**, with the XPv4 dual AABB/ball page hierarchy and a brute-force FP32
oracle.

4 microphones -> 6 pairs, 20 TDOA bins per pair = 120 active dims (+8 zero
padding). A candidate position `p` has a multi-hot key `K_p` with exactly one
bin per pair, `bin_k(p) = quantize((||p-m_u|| - ||p-m_v||)/c)`. The GCC-PHAT
query `Q` holds a weight per `(pair,bin)`, so

```
<Q,K_p> = sum_k Q[k, bin_k(p)]      (the steered response power)
```

Keys are indexed into pages of 256 and chunks of 16; each block stores the int8
box `[L,U]`, the centroid `mu` and the exact radius `R = max_t ||K_t-mu||`.
Pruning uses

```
UB(B) = min( sum_d max(Q_d L_B[d], Q_d U_B[d]),  <Q,mu_B> + |Q| R_B )
```

Both terms are provably `>= max_t <Q,K_t>` (Hölder for the box, Cauchy-Schwarz
for the ball). Pages below `m_best-DP` contribute through their mean, chunks
below `m_best-DC` through theirs, the rest are evaluated exactly.

## Measured on this machine (i7-7660U, 2 cores, WSL Ubuntu, gcc 13.3)

`SIGMA=0.05 DP=2 DC=1`:

```
Build+index: 846.1 ms (D=128, pairs=6, bins=20, active=120, N=1048576, sigma=0.050)
Brute force FP32: 279.6 ms  max=18.28772 arg=1026 (needle=123456)
XPv4: 100.0 ms | hits=1/1 (arg=1026) | cos=1.000000 | dlogZ=0.00069 | chunks 33201/65536 (50.661%)
Bound check (UB >= true max): 0 violations over 69632 blocks
Note: dims 120..127 are zero-padded.
exit 0
```

- **argmax exact**: XPv4 returns the same token as the exhaustive scan.
- **Softmax**: `cos = 1.0`, `dlogZ = 0.00069`.
- **Bound safety**: 0 violations over 4,096 pages + 65,536 chunks.
- **Pruning**: 50.661% of chunks opened -- weak (see below).

## Honest limits

- The planted source is not the unique argmax: with 20 delay bins many
  positions share the same TDOA bin vector, so the best-matching bin vector is
  degenerate. Both paths agree on the same representative (`1026`); this is
  quantization coarseness, not a bug.
- Pruning is weak (50.7% opened). Raising `DP`/`DC` does not help here: the same
  33,201 chunks survive, so the bound itself is the limit, not the margins.
- Only 120 of 128 dims carry signal; dims 120..127 are zero padding.
- The bounds are exact FP32 real arithmetic (the XPv4 algebra, not the int8
  quantized production kernel); `DP`/`DC` are heuristic margins.
- One synthetic dataset (page-clustered candidate positions, synthetic
  GCC-PHAT). It is not a claim about a real microphone array or room.

## Build and run

Linux or WSL (POSIX):

```bash
gcc -O3 -march=native xp_sonar_d128.c -o xp_sonar_d128 -lm
./xp_sonar_d128                 # SIGMA=0.05 DP=2 DC=1
SIGMA=0.02 DP=5 DC=2 ./xp_sonar_d128
```

or `./run.sh` / `make run`.

## License

MIT.
