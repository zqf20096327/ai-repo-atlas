# ModernOps888/the-forge

⭐ 13 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ModernOps888/the-forge) · [官网](https://infinitytechstack.uk/the-forge) · 个人维护

**多 LLM 竞争进化生成代码的多智能体代码演化平台**

以 Python 编排的多智能体代码演化平台：让多个 LLM 对同一编码挑战生成解法，经 Vitalis JIT 编译器 7 道门（词法/解析/类型检查/编译/执行等）判定，再用交叉、变异、选择等进化算子繁殖数百代。提供 Agent Factory 按工件类型（agent、MCP server、API、CLI、Rust 库等 18 种）生成并部署代码、六维适应度评分、三层记忆、自我改进引擎，附带 CLI、Web 仪表盘与安全层（认证、预算上限、默认禁用 shell 执行）。运行需 Python 3.12+ 与至少一个厂商 API key，定位为本机使用工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 个 LLM 竞争生成代码，Vitalis JIT 编译器作为中立裁判（7 道门）
- 进化引擎含 6 种选择算法、3 种交叉算子、5 种变异算子与六维适应度评分
- Agent Factory 支持 18 种工件类型生成并附带部署文件
- 安全层：loopback 绑定、预算门、路径监禁、默认禁用 shell/自我改进

## 适用场景

- 让多个 LLM 生成同一功能的实现并按适应度演化择优
- 批量生成并部署 MCP server、API、CLI 等工件脚手架
- 在本地预算受限环境下运行带成本上限的代码生成实验

## 场景标签

`多智能体` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L3: ### Multi-Agent Code Evolution Platform
> L25: The Forge takes solutions from multiple LLMs, compiles them through a real JIT compiler (Vitalis), benchmarks them 
> L49: |**API Key**|Any vendor|At least one: OpenRouter, Anthropic, OpenAI, Google, or DeepSeek|

## 星数曲线

```mermaid
xychart-beta
    title "ModernOps888/the-forge 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-29"]
    y-axis "stars" 12 --> 15
    line [14, 13, 13]
```

2026-11-30 14 → 2026-12-29 13（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `4807c13c49bb` · [字段定义](../../DATASET.md)*
