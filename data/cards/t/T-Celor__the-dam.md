# T-Celor/the-dam

⭐ 3 · Rust · NOASSERTION · 推送 2026-11-11 · [GitHub](https://github.com/T-Celor/the-dam) · 个人维护

**为 Claude Code/Codex/Copilot 减少Token消耗的本地Rust插件**

以插件形式装入 Claude Code、Codex 与 GitHub Copilot CLI 的本地工具，机制包括：对 Bash/Grep/MCP 等工具输出做无损模板化压缩（重复输出减少至多 24% token）、网页抓取转 Markdown、本地代码图谱（10 种语言的定义/调用/导入关系）、按使用情况提议裁剪未用工具、重复失败时的循环守卫与跨会话学习的 facts、以及基于 EGM 的设计评审流程（多位不携带上下文的评审者，只读变更小节）。预构建二进制覆盖 Windows/Linux/macOS 主流架构，其他系统可用 cargo 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工具输出无损压缩：模板+值表，逐条与源核对后交付模型，原文留存本地
- 本地代码图谱：10 种语言的定义/调用/导入关系，会话启动时重建
- 循环守卫与跨会话 learned facts（3 次会话确认后生效）
- EGM 评审：四位只读变更小节的 fresh reviewer，直至两轮干净通过

## 适用场景

- 长会话中降低 Claude Code 的 token 与成本开销
- 对大型仓库搜索结果做压缩后再交给模型
- 让设计文档经无上下文评审者循环审查直至收敛

## 场景标签

 · 领域:开发者工具/LLM 使用优化

## 证据(README 行号)

> L5:  Spend fewer tokens in Claude Code, Codex and Copilot without losing a line.
> L19: /plugin marketplace add T-Celor/the-dam
> L125: `dam graph` records who defines, calls, extends and imports what in 10 languages, plus document headings and links

## 星数曲线

```mermaid
xychart-beta
    title "T-Celor/the-dam 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `d0014eb44576` · [字段定义](../../DATASET.md)*
