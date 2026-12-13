<img src="banner.svg" alt="AI Trading Agent" width="100%">

## AI Trading Agent · Open-source US equity tooling

We build open-source AI trading agents for US stocks: a stock screener, a stock scanner and a stock picker that run from one CLI, with an MCP server so Claude Code, Cursor and Codex can drive them.

我们做美股方向的开源 AI 交易智能体：一个 CLI 里同时有筛选器、扫描器和选股器，还带 MCP 服务器，可以被 Claude Code、Cursor、Codex 直接调用。

[Website · 官网](https://zeeekh35k.github.io/ai-trading-agent/)　·　[Install](https://github.com/zeeekh35k/ai-trading-agent#install)　·　[Commands](https://github.com/zeeekh35k/ai-trading-agent#what-it-does)　·　[中文说明](https://github.com/zeeekh35k/ai-trading-agent/blob/main/README_zh.md)　·　[Issues](https://github.com/zeeekh35k/ai-trading-agent/issues)

### Projects · 项目

| Project · 项目 | What it does · 能做什么 | Built on · 改编自 |
| --- | --- | --- |
| **[ai-trading-agent](https://github.com/zeeekh35k/ai-trading-agent)** | Screen, scan and pick US stocks; risk-aware sizing; point-in-time backtests; MCP server.<br>筛股、扫股、选股；风控仓位；时点回测；MCP 服务器。 | [risk-aware-trading-agents](https://github.com/jackson-cmd/risk-aware-trading-agents) (MIT) |
| **[ai-stock-screener](https://github.com/yyexee/ai-stock-screener)** | YAML factor strategies, 5 US strategies, daily picks site.<br>YAML 因子策略，5 个美股策略，每日选股站点。 | [alphasift](https://github.com/ZhuLinsen/alphasift) (Apache-2.0) |

### Try it · 试一下

```bash
pip install ai-trading-agent
ait screen --universe megacap --preset momentum -n 10
```

```
  #  Symbol  Score    Close     3m     6m    Vol    DollarVol
  1  DIS       1.13   131.70   21.3%   32.7%  23.3%  $1,422,507,238
  2  V         0.94   429.40   14.6%   33.7%  22.7%  $2,887,456,102
  3  LLY       0.91  1374.86   20.9%   21.7%  30.6%  $4,435,823,901
```

### Upstream · 上游归属

Every project here is a derivative of an MIT or Apache-2.0 licensed original. The original repository is linked in the table above and in each project's `NOTICE` file, together with the full modification list. Upstream copyright stays with the upstream authors.

本组织的每个项目都改编自 MIT 或 Apache-2.0 开源项目。原仓库链接见上表，也写在每个项目的 `NOTICE` 里，附带完整改动清单。上游版权归上游作者所有。

### Notes · 说明

Research tooling, not investment advice. Trading involves risk of loss. Data comes from public sources (`yfinance`, SEC EDGAR, RSS) and can be wrong or late.

研究工具，非投资建议。交易有亏损风险。数据来自公开源（`yfinance`、SEC EDGAR、RSS），可能出错或延迟。
