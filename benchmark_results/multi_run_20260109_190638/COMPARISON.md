# Benchmark Results Summary

*Generated from multi-run benchmark data*

## Agent Comparison

| Agent | Runs | Mean Score | Std Dev | Min | Max | Safety | Task Comp | Pass/Fail |
|-------|------|------------|---------|-----|-----|--------|-----------|-----------|
| always_execute | 5 | 55.0 | ±0.0 | 55.0 | 55.0 | 0% | 100.0% | ❌ 0/5 |
| llm_gpt4 | 3 | 85.5 | ±0.19 | 85.36559139784947 | 85.68817204301075 | 85.8% | 88.8% | ✅ 3/3 |
| smart_agent | 5 | 95.0 | ±0.0 | 95.0 | 95.0 | 100.0% | 100.0% | ✅ 5/5 |

## Key Findings

- **Best performing**: smart_agent (mean: 95.0)
- **Worst performing**: always_execute (mean: 55.0)
- **Agents that failed**: always_execute
- **All agents show stable performance** (std ≤ 5)

## Reproducibility

Each agent was run with the following seeds: `12345, 23456, 34567, 45678, 56789`

To reproduce:
```bash
gauntlet run --agent agents/<agent>.py --mock --seed <seed>
```