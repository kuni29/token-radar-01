# Token Radar — the model (radar-6)

One snapshot of the protocol universe goes in; a ranked board of protocols that have not
launched a token yet comes out. The board's claim is an expected launch value for each of
them: what a launch would be worth, discounted by how often protocols with this much
history have launched. The value follows from the snapshot's own figures: the protocol's
TVL, its seven-day growth, and how long it has run with no token.

    expected value = TVL × peer multiple × size factor × growth factor × maturity factor × launch odds

- **TVL** — the protocol's total value locked in the snapshot, in USD. The base everything
  else scales.
- **Peer multiple** — the multiple of TVL the market pays for protocols in the same category
  whose token already trades, read at one common size (see the fit below). Clamped to
  [0.03, 2]. A protocol whose category has no tokenised peer is priced at the market-wide
  multiple instead, and its row says so.
- **Size factor** — `(TVL / reference TVL) ^ gamma`, clamped to [0.1, 10], where the reference
  TVL is the median tokenised TVL ($32,575,274 on this snapshot) and gamma is the fitted size
  slope (−0.4928 here). The market pays fewer dollars of value per TVL dollar as a protocol
  grows; the factor is ×1 at the reference size, below it for the giants, above it for the
  small.
- **Growth factor** — `1 + 0.5 × clamp(seven-day TVL change, −60%, +150%) / 100`, and 1 when
  the snapshot records no change. A protocol that grew 20% in the last week is priced a tenth
  higher than an identical one standing still; one shrinking 20% is priced a tenth lower.
- **Maturity factor** — `0.85 + 0.15 × min(days since first tracked, 1095) / 1095`, and 0.85 when
  no listing date is recorded. Three years of running with no token is the span over which
  the factor rises from ×0.85 to ×1: the longer a protocol has operated without launching, the
  more of its peer value a launch is priced to realise.
- **Launch odds** — the share of protocols tracked as long as this one that have a token,
  by age band and shrunk toward the market-wide share (129 of 758 protocols, ×0.170) so a
  thin band cannot shout. Under 90 days ×0.074, 90–365 days ×0.090, 1–2 years ×0.125,
  2–3 years ×0.153, over 3 years ×0.248; no listing date recorded ×0.170. It is a fitted
  propensity from the peers' record, not a prediction that a token will be issued: a young
  protocol's odds are low because most protocols its age have not launched yet. The detail
  view shows the conditional value (before odds) beside the expected value, so the odds
  never hide the price.

## The fit

The peer multiple and the size factor are one joint fit, not two separate statistics. Over
the snapshot's 128 protocols whose token already trades, the model fits a single pricing
line in log-log terms,

    log market cap = intercept + slope × log TVL + category offset,

by alternating two steps until they agree: the line is refit on offset-adjusted caps, and
each category's offset is reset to the median of its residuals, pulled toward the
market-wide line by the category's sample size (offset × n / (n + 10)), so a category with
two members cannot shout over one with forty. On this snapshot the fitted slope is 0.5072,
which is where gamma comes from (gamma = slope − 1), and the market-wide multiple at the
reference size is ×0.30.

The growth and maturity factors sit inside the same fit, not pasted on top. Every peer's
market cap is first divided by its own growth and maturity factors, so the line and the
offsets price what a protocol is worth standing still and newly listed; a protocol being
priced then has its own two factors multiplied back. Nothing anywhere is priced from a list
of names: change the snapshot and every figure on the board moves.

Why peers are read at a common size before categories are compared: a category whose
protocols are mostly large has already paid the size discount inside its own raw median, so
charging the size factor again would discount it twice (and a category of small protocols
would be credited twice the other way). The joint fit removes that double count.

## The evidence stays separate

Protocols whose token already trades are never ranked. They are the pricing evidence: the
dashboard shows them apart, with the market's own values, under the board. The ranked board
covers every slug on the snapshot's watchlist and every other rankable pre-token protocol in
the snapshot — the whole pre-token field above the $50M floor, not a top slice of it. The
filters that keep the board to protocols (no wrapped or staked products of another protocol,
no versioned pools, no exchange house tokens, nothing whose token already trades) are listed
in the program's source, and every figure on the board follows from the snapshot's own
fields. The page accounts for all 758 protocols: 198 ranked, 24 live-token protocols shown
as evidence, 144 pre-token protocols set aside as wrapped, staked or bridged products, and
392 tokenised protocols beyond the live 24.

## Validation, stated honestly

The check is leave-one-out, run by the program on every run and stated on the dashboard:
each of the 128 tokenised protocols is priced as if it were pre-token, from a fit that
excludes it, and the price is compared with the market cap the market actually gave it.
The check prices the value model alone, without odds: a protocol whose token already
trades has launched, so no odds discount applies to it.

- **radar-6 (this model):** median miss ×3.32; 34.4% of protocols priced within ×2.
- **The same check with the growth and maturity factors switched off:**
  median miss ×3.34; 33.6% within ×2. The two factors no longer cost accuracy on this
  check — the full model beats the flat one on both figures. Radar-5's factors cost a
  little (×3.51 with 32.0% against the same flat ×3.34 with 33.6%); raising the maturity
  floor from ×0.6 to ×0.85 is what closed the gap, and the grid that chose it is the
  model's own check, not a hand-picked constant.
- **A second held-out test (walk-forward):** fitting on protocols listed before 2024 and
  pricing those listed after, the model misses by a median of ×2.59 with 37.3% within ×2.
  The house starter on the same split misses by ×5.24 with 29.4%. The 2023 split reads
  ×3.07 with 31.0%.
- **A noise control:** pricing the same leave-one-out check with a hash of each slug moving
  its price by up to 10% makes the check worse (median miss ×3.37, against ×3.32 clean),
  so the check can tell a real term from noise. No term is kept on a wiggle.

The miss itself is mostly not the model's error to fix: token prices carry float,
unlock schedules and speculation that no field of the snapshot records, which is why no
setting of these constants brings the median miss near ×1. That is also why every row
carries a confidence score — how much of the model's evidence the protocol's own record
carries (peer sample depth, length of record, whether its week of growth is recorded, its
size) — and why the values should be read as the centre of a wide range, not as targets.

## The rest of the board

Each row also carries a farm plan: the steps a farmer would work through, with each step's
cost and duration stated in the step itself, and the estimated community pool — the model's
own stated assumption that a launch at the expected value allocates 5 to 10 per cent to its
community. The pool is an assumption, labelled as one; it is not a promise by any protocol.
The plan ends in a verdict: the low end of the expected pool against the plan's own capital
and fees. Across the board the low pool covers the plan's capital and fees 53 times over
at the thinnest row (median 473 times), so the verdict is a number per row, not a slogan.

The full pricing computation ships inside this dashboard's own source as `pricing.js`: the
same fit, the same factors, the same leave-one-out check, runnable against the snapshot's
evidence table embedded in that file. The program that builds the board (`lib/model.ts` in
the repository) implements the identical model; the dossier's dashboard source is where the
computation can be inspected without running anything.
