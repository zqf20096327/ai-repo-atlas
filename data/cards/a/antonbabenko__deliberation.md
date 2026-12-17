# antonbabenko/deliberation

⭐ 196 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/antonbabenko/deliberation) · [官网](https://usedeliberation.com/) · 个人维护

**MCP 服务器：让多个模型对编码方案给出第二意见与共识裁决**

Deliberation 是一个 MCP 服务器与 Claude Code 插件，在提交代码或方案前将同一输入发送给其他厂商的模型并返回一份裁决。机制上：/consensus 流程先让宿主 agent 记录自己的盲判意见，再由 GPT、Gemini、Grok、本地及 OpenRouter 模型独立评审；收敛需达到法定人数且全部通过，被驳回的问题需留下书面理由，分歧保留在报告中，最终决定留给人。支持任意 MCP 宿主（Codex、Cursor、Kiro、OpenCode 等），需至少配置一个 provider。附带本地只读仪表盘与按模型度量价值的分析器。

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

- 盲判机制：宿主 agent 先记录自身裁决再看评审团意见
- 跨厂商仲裁：GPT/Gemini/Grok/本地/OpenRouter 400+ 模型评审同一输入
- 分歧可视化：被驳回问题保留书面理由， dissent 不被隐藏
- 内置分析器报告每模型延迟、token 与一致性，标记应剔除的模型

## 适用场景

- 提交 diff 前让多个模型交叉审查真实 bug、安全与测试缺口
- 让三个模型对架构方案辩论并输出分歧矩阵
- 通过仪表盘跟踪各模型的实际价值并剔除低贡献模型

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L10: Deliberation is an MCP server and Claude Code plugin. In `/consensus`, your agent records its own verdict before it
> L83: It is not tied to Claude Code. The same MCP server runs on any MCP host, and Codex, Cursor,
> L88: You can use any subset of the providers. Deliberation detects which are configured and routes

## 星数曲线

```mermaid
xychart-beta
    title "antonbabenko/deliberation 星数(近 11 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-17"]
    y-axis "stars" 183 --> 197
    line [184, 186, 187, 188, 189, 190, 191, 192, 193, 196, 196]
```

2026-11-18 184 → 2026-12-17 196（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `88a9101e92e1` · [字段定义](../../DATASET.md)*
