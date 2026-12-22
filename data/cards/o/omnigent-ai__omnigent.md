# omnigent-ai/omnigent

⭐ 11,889 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/omnigent-ai/omnigent) · [官网](https://omnigent.ai) · 组织维护 · 中文 README

**为开发者的多套 AI 编码 Agent 提供统一编排层的元框架**

Omnigent 定位为开源 meta-harness：在 Claude Code、Codex、Cursor、Devin 等多套 Agent 运行时之上提供统一编排层，可在同一会话中混合多个 harness 与 YAML 自定义 Agent、互换而不重写。会话可在终端、浏览器、手机与 macOS 桌面应用间同步，支持团队实时协作与云端沙箱（Modal、E2B、Kubernetes 等）托管，并可施加审批、费用上限、工具范围等治理策略。要求 Python 3.12+、uv、git；Windows 原生为降级模式，部分功能需 Linux/macOS。状态为 alpha。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 统一编排 17+ 种 harness（Claude Code、Codex、Cursor、Devin 等），可互换不重写
- 会话跨终端/浏览器/手机/桌面应用实时同步，支持团队协作与 fork
- 云端沙箱托管（Modal、E2B、Kubernetes、Databricks 等 11 种后端）
- 策略治理：风险动作审批、费用上限、工具访问限制

## 适用场景

- 在同一个会话中混合使用多套编码 Agent 并互相审查
- 从手机或浏览器接管在本地终端启动的 Agent 会话
- 在云端沙箱中运行 Agent，不占用本地电脑
- 为团队 Agent 会话配置审批与费用限制策略

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: ### The open-source meta-harness for all your AI agents.
> L5: Omnigent is an open-source **meta-harness** that gives you a common orchestration layer over Claude Code, Codex, Cur

## 星数曲线

```mermaid
xychart-beta
    title "omnigent-ai/omnigent 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 11454 --> 11928
    line [11493, 11510, 11557, 11578, 11584, 11586, 11600, 11619, 11644, 11666, 11683, 11688, 11695, 11709, 11739, 11750, 11761, 11772, 11790, 11805, 11814, 11833, 11848, 11866, 11875, 11889]
```

2026-11-23 11,493 → 2026-12-22 11,889（+396）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `98507f951093` · [字段定义](../../DATASET.md)*
