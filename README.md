# The Loser Point

**Do NHL teams shoot less when a regulation tie guarantees both sides a standings point?** This project uses real NHL games to compare how shot rates change late in tied games versus when a team trails by one goal. It also explores how alternative point systems would change recorded standings if game outcomes stayed the same.

## Start with the research

This default branch is the original scaffold. The [research branch](https://github.com/davidgold00/loser-point/tree/Phase4) contains the later models, robustness checks, and standings counterfactual code. Its findings are research results, not a finished app.

- **Regular season:** In the documented model, the late-game shift in unblocked shot attempts for tied teams was **5.6% lower** than the corresponding shift for teams down one goal (95% interval: **3.0% to 8.1% lower**).
- **Important check:** The gap was larger in playoff games (**13.2% lower**), where there are no standings points. The association alone does not show that the overtime-loss point caused the regular-season pattern.

[Main model and comparison group](https://github.com/davidgold00/loser-point/blob/Phase4/docs/decisions/0009-main-model-choices.md) · [Playoff and second-period checks](https://github.com/davidgold00/loser-point/blob/Phase4/docs/decisions/0010-playoff-placebo-not-null.md) · [Counterfactual design](https://github.com/davidgold00/loser-point/blob/Phase4/docs/decisions/0015-counterfactual-standings.md)

## Rules and data

The NHL began awarding a point to regular-season overtime losers in **1999–2000**; it added the shootout in **2005–06**. Do not treat those as the same rule change. [NHL historical rule changes](https://records.nhl.com/history/historical-rule-changes)

[MoneyPuck](https://moneypuck.com/data.htm) provides shot-level data from 2007–08 onward; it includes goals, saves and misses, but not blocked shots. The research branch documents the NHL schedules and standings and the separate historical goal-timing data used for earlier comparisons. The modern MoneyPuck sample by itself cannot identify what changed when the original overtime-loss point was introduced.

## Run the research branch

Use Python 3.11+ and [uv](https://docs.astral.sh/uv/). The research branch's Makefile lists the data download, panel, analysis and test steps. The full pipeline downloads external data; `make test` does not reproduce the published estimates by itself.

```sh
git clone --branch Phase4 https://github.com/davidgold00/loser-point.git
cd loser-point
uv sync --extra dev
make test
make data panel analysis
```

[Research Makefile](https://github.com/davidgold00/loser-point/blob/Phase4/Makefile) · [Methodology and scope](https://github.com/davidgold00/loser-point/blob/Phase4/docs/methodology.md)
