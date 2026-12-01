# juyterman1000/entroly

⭐ 489 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/juyterman1000/entroly) · [官网](https://juyterman1000.github.io/entroly/docs/index.html) · 个人维护

**为编码 Agent 与 LLM 应用做上下文预算与恢复的本地工具层**

Entroly 为 AI 编码代理与 LLM 应用提供上下文选择、验证与恢复的本地工具：在 token 预算内挑选证据并生成 receipt，记录保留与省略的原因；通过 WITNESS 标记无来源支撑的回答，并从内容寻址的本地存储精确恢复被省略的原始片段；entroly-work 可从仓库证据重建未完成任务供另一 Agent 接续。提供 pip/npm/Homebrew/Docker 安装、Python SDK、本地代理与 MCP 集成，本地运行无需 API key。对源码类内容 recover 仅返回省略部分而非完整原文。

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

- token 预算内证据选择，receipt 记录省略原因并支持精确恢复
- WITNESS 验证回答与源码的对应关系，标记无支撑声明
- entroly-work 从仓库证据重建跨 Agent 未完成工作
- SDK/代理/MCP/编辑器插件多种接入路径，本地运行无需 API key

## 适用场景

- 在上下文预算受限时为编码 Agent 挑选相关代码并保留恢复手段
- 校验 AI 回答是否被仓库源码支撑
- 在 Claude Code、Codex 等不同 Agent 之间接续未完成任务
- 通过本地代理压缩长会话中过大的工具输出

## 场景标签

`Agent 记忆` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L53: Entroly provides context assurance and token-efficiency tooling for AI coding
> L69: The product guide covers local memory, the provider

## 星数曲线

```mermaid
xychart-beta
    title "juyterman1000/entroly 星数(近 9 点)"
    x-axis ["2026-10-29", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-16", "2026-11-23", "2026-12-01"]
    y-axis "stars" 478 --> 490
    line [480, 483, 479, 483, 485, 486, 488, 489, 489]
```

2026-10-29 480 → 2026-12-01 489（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `8621818b8226` · [字段定义](../../DATASET.md)*
