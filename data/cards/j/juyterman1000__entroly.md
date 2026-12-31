# juyterman1000/entroly

⭐ 500 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/juyterman1000/entroly) · [官网](https://juyterman1000.github.io/entroly/docs/index.html) · 个人维护

**面向编码 agent 与 LLM 应用的本地上下文压缩与核验层**

Entroly 为 AI 编码 agent 和 LLM 应用提供 token 效率工具：Context Assurance 层在 token 预算内选取证据，Context Receipts 记录保留/省略内容及原因，并可从内容寻址的本地存储恢复被省略的原始字节；WITNESS 用于核对回答是否被源码支持；entroly-work resume 可在切换 agent 时重建未完成工作。通过本地代理、MCP 服务器或编辑器 prompt hook 接入，无需改代码，本地运行无需 API key。注意：答案质量评估、代理账单节省等不在此工具证明范围内，原生引擎缺失时查询条件选择不可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- token 预算内证据选择 + receipt 记录省略原因并可精确恢复原文
- WITNESS 核对回答与源码，输出 fail-closed 验证可接入 GitHub Actions
- entroly-work resume 从仓库证据重建跨 agent 的未完成工作
- 多途径接入：代理、MCP、VS Code/Claude Code/Cursor/Kiro 插件

## 适用场景

- 压缩发给模型的上下文并保留可恢复证据
- 检查 agent 回答是否被源码支持
- 任务中途切换编码 agent 时接续未完成工作
- 通过代理检查并优化 API 输入 token 成本

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L44:  Open source. Works through VS Code, Claude Code, Cursor, Codex, OpenClaw, GitHub Copilot, Aider, and OpenAI/Anthro
> L65: Entroly provides token-efficiency tooling for AI coding agents and LLM apps.
> L66: Its Context Assurance layer selects evidence within a token budget. Context Receipts

## 星数曲线

```mermaid
xychart-beta
    title "juyterman1000/entroly 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 488 --> 501
    line [489, 491, 492, 493, 495, 496, 495, 496, 497, 498, 499, 500]
```

2026-12-02 489 → 2026-12-31 500（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a0001e967a39` · [字段定义](../../DATASET.md)*
