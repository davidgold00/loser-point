# The Loser Point

**Do NHL teams take fewer chances late in tied games when getting to overtime guarantees each team a standings point?** The analysis compares late-game changes in unblocked shot attempts for teams that are tied versus teams trailing by one goal. It also re-scores completed seasons under alternative points systems.

## What the evidence shows

- **Regular season:** The late-game shift in unblocked shot attempts was **5.6% lower** for tied teams than for teams trailing by one (95% interval: **3.0% to 8.1% lower**).
- **Playoffs:** The same gap was **13.2% lower**, even though playoff games do not award standings points. The regular-season association does not establish that the point caused more conservative play.
- **Standings replay:** The scorer reproduced five official standings statistics for all **584 team-seasons** before changing the point rules. The alternative tables hold game outcomes fixed and approximate tiebreaks. They show how the same results would be re-scored, not how teams would play under a new rule.

[Model choices](docs/decisions/0009-main-model-choices.md) · [Playoff and second-period checks](docs/decisions/0010-playoff-placebo-not-null.md) · [Standings validation and rules](docs/decisions/0015-counterfactual-standings.md)

## Data and scope

[MoneyPuck](https://moneypuck.com/data.htm) supplies modern shot data from 2007–08 onward. The NHL supplies game results, season formats and standings. The project treats earlier historical goal timing as a separate source; the modern shot series does not span the 1999–2000 introduction of the overtime-loss point or the 2005–06 introduction of the shootout. See [the research design](docs/methodology.md) for controls, assumptions and caveats.

## Reproduce from this branch

Use Python 3.11 or later and [uv](https://docs.astral.sh/uv/).

```sh
git clone --branch Phase4 https://github.com/davidgold00/loser-point.git
cd loser-point
uv sync --extra dev
make test
make data panel analysis
```

The test target checks the code; it does not regenerate the research results. The full pipeline fetches external data for the panel and analysis. The [Makefile](Makefile) lists the commands in order.

## Repository map

- `src/loserpoint/ingest/`: fetch source data.
- `src/loserpoint/panel/`: build the score-state panel.
- `src/loserpoint/analysis/`: estimate shot-rate shifts and replay standings.
- [Decision log](docs/decisions/): choices and checks behind the published estimates.
