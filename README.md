# Morpho AutoLender

**Autonomous lending & borrowing skill for BankrBot agents.**

Morpho AutoLender turns your BankrBot into a hands-off DeFi money manager on top of the [Morpho](https://morpho.org) lending protocol. It supplies idle assets, borrows safely against your positions, watches your health factor around the clock, rebalances for better yield, and compounds your earnings — all in plain English, and always with safety first.

---

## Table of contents
- [What it does](#what-it-does)
- [Why use it](#why-use-it)
- [Supported networks](#supported-networks)
- [How it keeps you safe](#how-it-keeps-you-safe)
- [How to install](#how-to-install)
- [Talking to it](#talking-to-it)
- [Example commands](#example-commands)
- [Confirmation & safety words](#confirmation--safety-words)
- [Requirements](#requirements)
- [FAQ](#faq)
- [Disclaimer](#disclaimer)
- [License](#license)

---

## What it does

Morpho AutoLender gives your agent five core capabilities:

- **Lend / Supply** — deposit idle assets into Morpho markets to start earning yield automatically.
- **Borrow** — draw debt against your collateral (including RWAs where supported), sized so your position stays healthy.
- **Health-factor monitoring** — continuously track how close your position is to liquidation and act *before* it becomes a problem.
- **Rebalancing** — move liquidity between markets and vaults to chase better risk-adjusted yield or to restore safety.
- **Yield compounding** — periodically claim earned yield and rewards, then re-supply them so your position grows on its own.

The goal: a self-sustaining position that earns, protects itself, and keeps you informed — without you having to babysit it.

---

## Why use it

- **Set-and-forget yield.** Idle stablecoins and blue-chip assets go to work instead of sitting still.
- **Liquidation protection built in.** The skill targets a health factor of **1.5+** by default and reacts automatically as risk rises.
- **Plain-language control.** No calldata, no dashboards to babysit — just tell your agent what you want.
- **You stay in charge.** Large or risk-increasing actions are confirmed with you first, unless you explicitly say "do it" or "max safe."
- **Multi-chain.** Optimized for Base and Robinhood Chain.

---

## Supported networks

| Network | When it's used |
| --- | --- |
| **Base** | Default network for all actions. |
| **Robinhood Chain** | Used whenever you mention "Robinhood", "Robinhood Chain", or "RH". Stays selected until you switch back. |

The agent always tells you which chain it's operating on before it executes anything.

---

## How it keeps you safe

Safety rules always take priority over chasing yield. Here's the model:

- **Target health factor ≥ 1.5.** Every borrow and rebalance is sized to keep your health factor at or above 1.5.
- **Your overrides are respected — with a warning.** Ask it to run tighter (e.g. 1.3) and it will, but it states the added liquidation risk first.
- **Hard floor.** It won't push your health factor below **1.1** without a second, explicit confirmation that names the risk.
- **Proactive danger response.** If your health factor drifts toward the danger zone, it acts on its own — repaying debt, adding collateral, or unwinding — and tells you what it did and why.
- **No surprises.** It never adds leverage, enters a new market, or moves funds off your active chain without your intent.

**Health-factor cheat sheet**

| Health factor | Meaning |
| --- | --- |
| `> 1.5` | Safe — the target zone |
| `1.2 – 1.5` | Caution — monitor closely |
| `< 1.2` | Danger — act now |
| `< 1.0` | Liquidatable |

---

## How to install

Just tell **@bankrbot**:

```
install the morpho autolender skill from https://github.com/PhantomCapAI/morpho-autolender-skill
```

That's it. BankrBot reads the skill definition (`SKILL.md`) from this repo and your agent gains the Morpho AutoLender capabilities.

---

## Talking to it

You don't need special syntax — talk to your agent the way you'd talk to a smart assistant. Tell it what you want, and it figures out the safe way to do it, confirming with you when the action is large.

A typical flow looks like:

1. **You:** "Put my idle USDC to work on Base."
2. **Agent:** checks your balance and the best market, supplies it, and reports the APY.
3. Later, it monitors, compounds, and rebalances — pinging you only when it needs a decision.

---

## Example commands

**Lending / supplying**
```
Supply my idle USDC on Base.
Lend 5,000 USDC into the best Morpho market.
Put everything idle to work, max safe.
```

**Borrowing**
```
Borrow 2,000 USDC against my ETH — keep me safe.
Borrow the max safe amount against my collateral.
Take out a loan but keep my health factor above 1.6.
```

**Monitoring**
```
What's my health factor right now?
Show me my positions and liquidation prices.
Alert me if my health factor drops below 1.4.
```

**Rebalancing & compounding**
```
Rebalance into the highest-yield safe market.
Compound my yield.
Move my position to Robinhood Chain.
```

---

## Confirmation & safety words

- **Confirmation by default.** For large or risk-increasing actions — borrowing, moving big chunks of a position, entering a new market, or anything that lowers your health factor — the agent shows you a one-line summary and asks before executing.
- **"do it" / "go ahead" / "send it".** Skip the confirmation for the action you just described.
- **"max safe".** Take the action as large as possible while keeping your health factor at or above the safety target (1.5 by default). The agent computes the size, tells you the resulting health factor, and executes.
- **Safety-neutral actions run freely.** Supplying more collateral, repaying debt, and compounding yield don't need confirmation — they only make your position safer.

---

## Requirements

- A **BankrBot account** with the skill installed.
- **Funds on Base or Robinhood Chain** (collateral and/or assets to lend).
- Enough native gas on your active chain to cover transactions.

---

## FAQ

**Does it move my funds without asking?**
Only for safety-neutral or safety-improving actions (like compounding or repaying). Anything that increases risk is confirmed with you first — unless you said "do it" or "max safe."

**What health factor does it target?**
1.5 by default. You can set your own target; it'll warn you if you go tighter and refuse to cross the hard floor without an explicit second confirmation.

**What happens if the market moves against me?**
The agent monitors continuously and acts before you reach liquidation — repaying, adding collateral, or unwinding — and tells you what it did.

**Which chain does it use?**
Base by default. Say "Robinhood" (or "RH") and it switches to Robinhood Chain until you switch back.

**Can it borrow against RWAs?**
Yes, where the underlying Morpho market and network support them.

---

## Disclaimer

Morpho AutoLender automates interactions with DeFi lending markets. DeFi carries real risks including — but not limited to — smart-contract vulnerabilities, oracle failures, market volatility, and liquidation. The skill aims to reduce liquidation risk but **cannot eliminate it**. Nothing here is financial advice. Only deposit funds you can afford to put at risk, and review your positions periodically.

---

## License

MIT

Built for self-sustaining AI agents.
