# aorwall/moatless-tools

⭐ 649 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/aorwall/moatless-tools) · 个人维护

**在大型代码库中用 LLM 编辑代码的实验工具库**

探索如何将正确上下文插入 prompt 并处理响应、以编辑既有大型代码库的实验性工具库；以 SWE-bench 基准验证思路，提供 Docker 多服务运行（含 Web UI）、PyPI 与源码安装，支持 Python 示例构建 agent 流程；内置 SWE-Bench 评测脚本，支持多种 flow（函数调用/ReACT）与通过 LiteLLM 配置的多模型。README 注明作者不再积极维护，已转向 Moatless 项目；配套论文为 SWE-Search。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 以 SWE-bench 验证思路，Claude 4 Sonnet 报告 70.8% solve rate
- Docker 启动多服务并提供 http://localhost 的 UI
- 支持函数调用与 ReACT 两种 flow，覆盖无函数调用模型
- 提供 verified 模型配置表与多种数据集切分

## 适用场景

- 在 SWE-Bench 上评测 LLM 修复代码的能力
- 实验工具与上下文注入方式驱动的代码编辑 agent
- 复现论文 SWE-Search 的相关实现（moatless-tree-search）

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L6: Moatless Tools is a hobby project where I experiment with some ideas I have about how LLMs can be used to edit code 
> L85: 1. At least one LLM provider API key (e.g., OpenAI, Anthropic, etc.)
> L119: ## Flows

## 星数曲线

```mermaid
xychart-beta
    title "aorwall/moatless-tools 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-19", "2026-12-20", "2026-12-30", "2026-12-31"]
    y-axis "stars" 644 --> 650
    line [645, 646, 647, 648, 649, 649]
```

2026-12-02 645 → 2026-12-31 649（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `be8dca40638c` · [字段定义](../../DATASET.md)*
