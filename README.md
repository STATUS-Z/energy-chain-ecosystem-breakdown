# Energy & Chain Ecosystem Breakdown

**Live:** [dune.com/za_chain/energy-chain-ecosystem-breakdown](https://dune.com/za_chain/energy-chain-ecosystem-breakdown) · Dashboard ID `217279`

Stacked pillars that make up the ecosystem Health Index. The page asks: what is driving health today, and how are the pillars moving?

**Question:** What drives ecosystem health, and how do the pillars move?

## How to read

| Zone | What you look at |
|------|------------------|
| **Crown** | Stacked Energy / Activity / Fee ease pillars |
| **Scoreboard** | Composite · largest pillar · 7d % Δ · gas↔energy link |
| **Story** | Pillar drill-downs |
| **Context** | Scatter (`x_axis` / `y_axis`) |
| **Vault** | Daily raw + % contribution |

**Bands:** Weak 0–24 · Soft 25–49 · Strong 50–74 · Hot 75–100

**Weights:** Energy 40% · Activity 30% · Fee ease 30%

## Formula

Each pillar is a ranked daily score. Stack them to rebuild the composite, then rank that composite:

```text
composite      = 0.40*Energy + 0.30*Activity + 0.30*FeeEase
health_index   = ROUND(100 * PERCENT_RANK(composite))
```

## Caveats

- Distillates (gasoline, diesel, jet) and residuals (bunker, asphalt) have no reliable on-chain coverage yet.
- Premium `rwa_multichain.*` sources are gated.

Queries refresh on a **13:00 UTC** schedule.

## Repo map

| Path | Role |
|------|------|
| [`sql/`](sql/) | Live-synced DuneSQL |
| [`docs/`](docs/) | Architecture and widget notes |

## Queries

| Query | ID |
|-------|-----|
| Pillar Stack | [8168881](https://dune.com/queries/8168881) |
| Scoreboard | [8168885](https://dune.com/queries/8168885) |
| Pillar Drilldown | [8168899](https://dune.com/queries/8168899) |
| Scatter Context | [8168908](https://dune.com/queries/8168908) |
| Vault Audit | [8168910](https://dune.com/queries/8168910) |

## Related

Combined index view: [Energy & Chain On-Chain Pulse](https://dune.com/za_chain/energy-chain-on-chain-pulse)

## Live platform status

The live Ecosystem dashboard still runs. After shipping, this account lost Dune write access (plan / terms change), so later methodology and caveat cleanups in this repo could not be pushed into the live queries or text widgets. Treat [`sql/`](sql/) and this README as the source of truth when they disagree with the live editor copy.
