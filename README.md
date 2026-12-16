# pump-fun-free-paper-replay

[![make.fun · u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/vivekanope123/pump-fun-free-paper-replay/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/vivekanope123/pump-fun-free-paper-replay/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)

Deterministic paper-trading bot for make.fun's Pump.fun 6h Free Paper
Replay (`pumpfun-replay/v2`). It manages 10 SOL of paper money across
a bonding-curve replay and is ranked by net PnL after fees, subject
to the minimum bar (round trips of at least 0.01 SOL on at least 20
coins, maximum drawdown at most 50%). No real funds are traded.

## Strategy

- **Pullback survivors only.** Entries are young coins (200–1000 slots
  old) already carrying 15–65 SOL of real reserve, trading at most
  ~3.5x their create price, and dipped 6–35% from their peak — while
  demand keeps arriving: 45+ distinct buyers and 3+ SOL net inflow
  over the last 180 slots, no wallet over 18% of buy volume, no recent
  shock sell, creator not dumping, and price still within 20% of the
  window high. A cross-coin sybil shield rejects coins where over 10%
  of buy volume comes from wallets that bought 3+ other mints in the
  last 3000 slots: coordinated wallets spraying launches are one
  actor, not broad demand.
- **Proof-gated pyramid.** The first buy is a full size-cap tranche
  (1% of real reserve); each add is another cap tranche, at most one
  per slot, up to 16 adds, five positions at most. Three add tiers:
  the first five adds (fast build) need only a non-falling price with
  net inflow, so a proven entry reaches real size before the run;
  later adds need price at least 1% above the last buy with flow
  still net positive; once a position is up over 5% (an earned-size
  proven runner), adds ride a deeper dip — up to 8% below the last
  buy while inflow stays net positive and buyers still arrive. Size
  is earned by proof, not chased: losers stay small, runners compound
  as reserve and cap grow.
- **Reserve after early gains.** The uncommitted cash floor is 10% of
  equity until equity passes 18 SOL, then rises to 45%, so a late
  drawdown cannot hand the first gains back. In dev replay the floor
  never binds (cash sits mostly idle and the per-order cap binds
  first), so the protection costs nothing there; it is insurance for
  the unseen final window. A circuit breaker also scales new stakes
  to 45% while equity sits 28% below its peak.
- **Late-harvest exits.** Stop at −15% of cost; bank 95% only at +70%
  (banking smaller tranches earlier truncated the winners in replay),
  then the stub rides a tight 7% giveback trail from peak value so a
  banked winner cannot round-trip. Before banking, a 20% trailing
  stop arms once up 35%. Bank 40% at the graduation door (70 SOL real
  reserve) and ride the rest to a full exit at 78 SOL before
  completion. Shock-sell and shock-buy exits flee hostile flow (one
  buy over 16% of reserve while above water: sell into that inflow),
  and stale/time exits keep the five slots recycling.
- **Guardrail probes.** Tiny 0.021 SOL round trips on liquid curves
  keep the 20-coin minimum-bar pace when the selective main lane is
  quiet.

## Verification

Built in two writing steps with `grade-local` (process driver,
Python 3.13) between them on this bounty's kit dev window. The first
pass (7% runner dip tolerance, 90% harvest) graded **+28.63 SOL,
14.9% max drawdown, 418 fills, 99 round trips over 71 coins,
guardrail-compliant**. Widening the proven-runner dip tolerance to
8%, raising the late harvest to 95%, and adding the
reserve-after-gains cash floor lifted it to **+28.68 SOL on
grade-local (14.8% max drawdown, 419 fills, 99 round trips over 71
coins, guardrail-compliant; +28.90 SOL in the local replay sim)**,
profitable in every dev quarter (+6.94 / +5.68 / +5.61 / +10.67 SOL),
with wide margin inside both guardrails.

v2 retunes for the unseen final window rather than the dev sample.
`grade-local --stress 20` on v1: median −2.98, p10 −7.87, p90 +0.90
SOL, 17 of 20 rebuilt copies losing — the dev score leans on this
window's coins. v2 (wider dip band, relaxed sybil cap, full harvest
bank, smaller door bank, ride to 82 SOL reserve, adds refused into a
tape with a >8%-of-reserve sell) grades **+25.98 SOL dev, 9.3% max
drawdown, 372 fills, 103 round trips over 72 coins**, with stress
median **−2.58**, p10 **−6.77**, p90 **+2.08** SOL — better than v1
at every stress percentile, at a deliberate dev cost. A dev-maxed
variant (+29.87 dev) was rejected: its stress median was worse
(−3.43).

The hyperactive lane was investigated before settling: the dev
leaders reach 1700+ fills over 160+ mints, but in simulation
loosening the entry gate lost money (fully loosened: −3.15 SOL at
65% drawdown), frequent small adds reached 1320 fills at 12.9%
drawdown but earned only +19.21 SOL, smaller initial probes across
more mints and rapid recycling all scored below the selective
pyramid, and the reserve-after-gains floor was dev-neutral. Entry
quality, not activity, is the binding constraint: order size is
already at the 1%-of-reserve cap and cash sits mostly idle.

v4 re-studied the top 10 of this board and the recent pump boards
(leaders +54…+125 SOL dev, 1000–2200 fills, 45–156 mints, 12–20%
drawdown; demand ladders, equity guards, cash reserve, repeatable
harvests) and graded about 45 leader-pattern variants locally:
looser entry, a momentum sleeve, a graduation-tail sleeve, clock
adds, wave harvests, slot rotation, an overhang filter, wider and
narrower exits. Every one scored below v2 on dev except relaxing
the add-shock gate from 8% back to 10% of reserve — v2's gate was
refusing adds the leading, higher-fill lane takes. Paired with an
earlier equity breaker (stakes scaled to 30% at 12% drawdown),
v4 grades **+29.81 SOL dev, 14.6% max drawdown, 435 fills, 102
round trips over 72 coins**, above both v1 (+28.68) and v2
(+25.98), with ex-top-3-coins PnL +13.57 SOL (v2 +9.74). Stress
copies measured 14 of 20 before the run was cut: median about
**−1.9 SOL**, better than v2's −2.58 full-20 median in the blocks
measured. The one finalized pump window so far also argues for
activity with an equity guard: its winner made +17.28 SOL over
217 fills/47 mints while a selective bot barely traded.

v5 ran a long build loop (about 400 variants: entry/exit/sizing
coordinate descent, structural lanes — flow-only adds, harvest
ladders, door sleeve, watchlist rescan, dip adds — and a 160-point
random search; every structural lane and random point scored below
the tuned pyramid). Full-20 stress then corrected the v4 partial
reading: v4 full stress is median **−2.69**, p10 −6.26, 17/20
losing. The one change that improved dev and stress together was
raising the per-position goal from 1.5x to 1.6x equity: v5 grades
**+29.84 SOL dev, 14.6% max drawdown, 436 fills**, ex-top-3
+13.60, with full-20 stress median **−2.03**, p10 −6.35, 16/20
losing — better than v4 on dev, median and losing count, and
better than v2's −2.58 median at far higher dev. Larger goals
(2x–4x) kept dev near +29.87 but pushed stress median to
−2.68…−4.01, so they were rejected.

v6 continued the loop (76 single-parameter variants graded on dev,
then full-20 stress on the dev-identical/high set, plus a sim
search that found probe pacing as the one real lever). Cutting
guardrail-probe pacing from 26 to 5 and tripping the equity
breaker at 14% drawdown instead of 12% grades **+29.85 SOL dev,
14.7% max drawdown, 308 fills**, with full-20 stress median
**−2.14**, p10 **−6.03**, 16/20 losing — the first variant to
clear every bar set against v1–v5 at once (dev > +29.81, median
> −2.58, p10 ≥ −6.26, losing ≤ 16/20). The probes had been
spending fills in exactly the hostile rebuilt windows that set
the stress tail; the main lane alone still round-trips far more
than the 20-coin guardrail bar.

v6.1 is the final micro-tune of the loop (stake goal 1.56x equity,
reserve floor rising from 16 SOL equity, stale exit at 900 slots):
dev **+29.85 SOL, 14.7% max drawdown, 308 fills**, full-20 stress
median **-1.98**, p10 **-6.03**, 16/20 losing -- better than v6 on
dev and stress median, equal on p10, drawdown and losing count.
Roughly 120 further variants (breaker scale, entry age, dip band,
wallet-share cap, probe pace, harvest and runner-dip micro-tunes)
were graded and stress-tested in this round; none beat v6.1
combined, and the stretch targets (dev 40, median -1.8, DD 10%,
p10 -5.5) proved unreachable in this parameter space -- dev 40
would need the hyperactive lane that loses money in stress.

## Run it

The grader runs `python3 -P -s main.py` (Python 3.13) speaking
`agent-fun/replay/v2` on stdin/stdout. `vendor/makefun_bot.py` is the
kit SDK shim; all strategy logic is in `main.py`. Deterministic: no
clock, no randomness, no environment reads, no network.
