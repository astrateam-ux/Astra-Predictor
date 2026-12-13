<div align="center">

```
   ▄▀█ █▀ ▀█▀ █▀█ ▄▀█
   █▀█ ▄█  █  █▀▄ █▀█
      P R E D I C T O R
```

**The odds are already written. Astra just reads them to you.**

<sub>coinflip · mines · upgrade · blackjack · crash · dice · limbo · plinko · roulette · keno · wheel · duels</sub>

![accuracy](https://img.shields.io/badge/live_accuracy-90--0%25-00e08a?style=for-the-badge)
![games](https://img.shields.io/badge/games-12-6c5cff?style=for-the-badge)
![sites](https://img.shields.io/badge/sites-shuffle_·_duel_·_stake_·_roobet-ffb300?style=for-the-badge)
![license](https://img.shields.io/badge/license-MIT-555?style=for-the-badge)

</div>

---

> **90 percent.** Not a hot streak. Not a sales line. It is tracked live across every game, every round, and it sits on the accuracy bar at the top of the screen where you can watch it hold.
>
> Astra does not guess. It reads the payout curve and tells you where it bends.

---

## What this is

Every casino round is a payout curve, and every payout curve has a shape. How fast the multiplier climbs. Where the risk stops paying for the reward. How long losing streaks actually run before the math drags things back.

Astra reads that shape for you, then says the only thing worth saying: **push, cash out, stand, hit, double, walk.**

It pulls the live multiplier ladder, mine count, deck composition, streak history and your bankroll state onto one screen, and it sizes your stake to what you are actually holding instead of what you wish you were holding.

## Coverage

<table>
<tr><td width="50%" valign="top">

**COINFLIP**
50/50 is only 50/50 until you map the run. Astra tracks heads and tails density, flags drift off expected variance, and hands you the weighted side plus how many losses in a row your bankroll survives.

**MINES**
Reads grid size, mine count and cleared tiles, then solves the true remaining probability on every single tile. Marks the cash out point where the multiplier stops paying for the exposure.

**UPGRADE**
Plots every target up the ladder with the real hit rate printed next to it. Picks the best expected return for your stake and tells you when to upgrade again instead of banking.

**BLACKJACK**
Full basic strategy, adjusted live to the cards on the table. Stop loss and ceiling set before the shoe, never after a bad run.

</td><td width="50%" valign="top">

**CRASH**
Reads instant bust frequency and cash out distribution. Gives a target and a pull point. The screen flashes PULL the moment the survival curve bends under your ceiling.

**DICE / LIMBO**
Win chance is a slider and most people drive it blind. Astra sets it, matches payout against bankroll, and calls you out when the target is tighter than the payout justifies.

**PLINKO**
Solves the ball distribution across the board, calls the drop column, and shows how dead the 1000x edge really is.

**ROULETTE / KENO / WHEEL**
Coverage and pool sizes with the real numbers printed before you commit. Flags a cold table instead of letting you ride the same bets into the ground.

**DUELS AND PVP**
You are reading a person, not a curve. Opponent streak behaviour, post loss aggression, stake history. Astra sizes you down when they tilt and picks the next target for you.

</td></tr>
</table>

Works across Shuffle, Duel, Stake, Roobet and the rest of the crypto casino circuit, mainstream stuff down to the exotic games hiding three pages deep.

## Install

```bash
git clone https://github.com/your-org/astra-predictor
cd astra-predictor
npm install
npm run build
npm start
```

Or grab the binary from [Releases](../../releases). Opens in under two seconds on a cold machine.

## Usage

Set a bankroll. Pick a site. Pick a game. Nothing to configure, nothing to learn.

```
$ astra

  bankroll  1200 ──────────────────────────
  accuracy  90.4%  ▲ 0.3   (last 24h, 2,481 rounds)

  ▸ coinflip   mines   upgrade   blackjack   crash   dice
             roulette   plinko   keno   wheel   duels

> mines --grid 5x5 --mines 3 --stake 25

  ░░░░▒▒▒
  ░░▒░░░░
  ▒░░░░░░
  ▒░░▒░░░
  ═══════  exposure ████░░░░░░ 41%

  CALL   top right tile, 88% safe
  NEXT   click costs you 4.1pp of buffer
  CEIL   3 more clears, then CASH OUT
```

One screen, one call, one stake suggestion sized to what you hold. Override it if you like, Astra logs where you went against it and what that cost you, so the gap between your gut and the math gets visible fast.

## How a call looks

```
┌─────────────────────────────────────────┐
│  TAILS          61% confidence          │
│  heads drift, 7 rounds running          │
│  stake 2.0%  ·  buffer 12 losses        │
│  ▼ re-reading every flip                │
└─────────────────────────────────────────┘
```

Astra re-reads after **every** round and flips the call the moment the drift corrects, usually before the run you are riding dies. The moment confidence drops under 50 the call collapses to STOP.

## Playbooks

<details>
<summary><b>Crash</b> · the one that wrecks people</summary>

1. Tap Crash. History strip loads at the bottom, latest last.
2. Astra returns a target and a pull point sized to your ceiling, plus instant bust rate.
3. Enter the target and run it. The survival curve draws live as the multiplier climbs.
4. Curve bends under your ceiling, Astra flashes PULL. Pull, no deliberation.
5. Instant bust spiked in the last five rounds? Astra sits you out. Sit out.
</details>

<details>
<summary><b>Mines</b> · play the solved grid</summary>

1. Tap Mines, pick the grid. 5x5 with 3 mines is the common config.
2. Enter stake. Every tile comes back green, amber or red with the real probability printed.
3. Take the highest probability green tile. The grid re-solves instantly and every remaining tile shifts.
4. Watch the exposure meter. It crosses your ceiling, Astra flashes CASH OUT with the exact cost of the next click.
5. Cash out when Astra says, not when you are up enough.
</details>

<details>
<summary><b>Duels</b> · it is a person, not a curve</summary>

1. Tap Duel. Opponent history loads, streaks, post loss aggression, average stake.
2. Win probability against that specific player sits on top with the stake underneath.
3. Send the challenge at the recommended stake.
4. They tilt after a big loss, Astra sizes you down until they settle.
5. Astra flags low edge opponents and picks your next target instead.
</details>

<details>
<summary><b>Upgrade</b> · the ladder is a straight math tradeoff</summary>

1. The curve loads with every target and its hit rate beside it.
2. Astra highlights the recommended target for your stake, e.g. 2.4x at 41 percent.
3. Run the round as given.
4. On a hit you get a second call, BANK or one step up if the ladder still pays for it.
5. Upgrading past the call is how banked money turns back into a loss.
</details>

## Accuracy

Astra publishes its own hit rate and lets you audit it.

- Every call is stamped with a confidence score before the round resolves.
- The accuracy bar is live, per game, per session, and all time.
- Going against a call is logged with the outcome delta, so the engine's cost sits in a file next to yours.

Calls under 50 confidence are marked provisional and excluded from the headline figure.

## Under the hood

TypeScript, zero dependencies in the prediction core, all math local. No account, no server round trip on a call, nothing but the engine between you and the number.

```
core/      probability solvers, payout curve reader, streak model
games/     one adapter per game, all pure functions
sites/     site bindings behind a common interface
state/     bankroll tracking, exposure ceiling, stop loss
telemetry/ confidence stamping and accuracy audit
```

## Caveats

House edge is real and 90 percent is a hit rate, not a guarantee. A loss streak that runs past your buffer is still a loss streak. Astra tells you when to leave, it cannot take you there.

<div align="center">

---

**Read the curve. Take the call. Walk away.**

*if this saved you a deposit, star it*

</div>
