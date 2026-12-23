# omnigent-ai/omnigent

⭐ 11,899 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/omnigent-ai/omnigent) · [官网](https://omnigent.ai) · 组织维护

**AI agent 元编排框架：统一调度多个编码 agent 并统一治理**

面向开发者的开源 agent 编排层（meta-harness）：在同一个会话中混用 Claude Code、Codex、Cursor、自定义 YAML agent 等多种 harness，支持一个 agent 审查另一个的产出；会话可在终端、浏览器、手机与 macOS 桌面应用间续接同步；提供策略治理（审批暂停、花费上限、工具范围限制）与云沙箱运行（Modal、E2B、Kubernetes 等）。当前状态为 alpha。安装支持脚本、pip/uv、Homebrew 与源码构建，Windows 原生模式功能受限（无文件系统/网络沙箱）。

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

- 同一会话混用多个 harness：Claude Code、Codex、Cursor、自定义 YAML agent 等
- 策略治理：风险操作审批、花费上限、工具访问限制，作用于服务器/单个 agent/单个会话
- 多设备实时协作：会话跨终端、浏览器、手机同步，可共享或 fork 会话
- 多种云沙箱运行时（Modal/E2B/Kubernetes 等），Linux 用 bwrap、macOS 用 seatbelt 做沙箱隔离

## 适用场景

- 在一个界面里同时监督多个编码 agent 并让它们互相审查
- 在手机或浏览器上续接终端里启动的 agent 会话
- 给团队的 agent 使用加审批与花费上限策略
- 在一次性云沙箱里运行 agent 而不占用本机

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: ### The open-source meta-harness for all your AI agents.
> L5: Omnigent is an open-source **meta-harness** that gives you a common orchestration layer over Claude Code, Codex, Cur
> L49: - **🛡️ Govern your agents.** Create

## 星数曲线

```mermaid
xychart-beta
    title "omnigent-ai/omnigent 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 11453 --> 11939
    line [11493, 11510, 11557, 11578, 11584, 11586, 11600, 11619, 11644, 11666, 11683, 11688, 11695, 11709, 11739, 11750, 11761, 11772, 11790, 11805, 11814, 11833, 11848, 11866, 11875, 11889, 11899]
```

2026-11-24 11,493 → 2026-12-23 11,899（+406）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `5827986ba530` · [字段定义](../../DATASET.md)*
