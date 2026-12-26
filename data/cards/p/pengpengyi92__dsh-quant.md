# pengpengyi92/dsh-quant

⭐ 82 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/pengpengyi92/dsh-quant) · 个人维护

**面向 AI agent 的量化研究工具插件，59 个工具覆盖全流程**

以 dsh 插件形式发布的量化研究工具集，提供 59 个 quant_* 工具，按数据、alpha、ML、风险、执行、生态 6 个域组织，一条 quant_research_pipeline 贯穿 PDAT→PET 流程（取数→因子→回测→风险→模拟→报告）。设计上以模型为主要消费者：工具契约写入系统提示、等长 null 对齐输出、规范化 JSON、纯函数可并行调用。0 个 Python 文件、21 个 TypeScript 源文件、零运行时依赖；需在 DSH harness 的 Node 运行时内加载。Python 数据源（akshare/tushare/baostock）通过通道知识库由 agent 按需调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 59 个 quant_* 工具覆盖数据/alpha/ML/风险/执行/生态 6 个域
- quant_research_pipeline 一次调用完成端到端量化研究流程
- 为 agent 设计的工具契约：null 对齐、规范化 JSON、全工具 IsConcurrencySafe
- 零运行时依赖，纯函数配手算基线，npm test 可离线验证

## 适用场景

- 在 dsh agent 环境中执行行情取数、因子评估与回测
- 运行模拟盘（paper trading）并生成 Markdown 研究报告
- 计算期权定价、债券久期、VaR 回测等风控指标
- 为自有策略插件选择数据源（按预算与用途给出建议）

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L47: dsh-quant's primary consumer is the **agent (the model), not the human** — a
> L66: - dsh-quant is a **dsh plugin** running inside the harness's Node runtime: same
> L78: **59 `quant_*` tools · 6 domains · 362 source tests · zero runtime deps**. Full positioning: pinned Issue #9.

## 星数曲线

```mermaid
xychart-beta
    title "pengpengyi92/dsh-quant 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-23", "2026-12-26"]
    y-axis "stars" 76 --> 83
    line [77, 78, 79, 80, 81, 82, 82]
```

2026-11-27 77 → 2026-12-26 82（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `63f736f08f7a` · [字段定义](../../DATASET.md)*
