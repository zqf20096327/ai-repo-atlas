# omnigent-ai/omnigent

⭐ 11,939 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/omnigent-ai/omnigent) · [官网](https://omnigent.ai) · 组织维护

**统一编排多家 AI coding agent 的开源元框架**

Omnigent 是一个元层编排框架（meta-harness），在 Claude Code、Codex、Cursor、Devin 等多种 agent 之上提供统一层：可在同一会话中混合运行多个 harness 与自定义 YAML agent，跨终端/浏览器/手机/桌面应用同步会话，并支持策略治理（审批、花费上限、工具限制）与沙箱执行（Modal、E2B、Kubernetes 等多种沙箱后端）。通过 shell 脚本、PyPI、Homebrew 或源码安装，需 Python 3.12+；状态标注为 alpha，Windows 为降级模式（不支持 tmux 包装器与 bwrap 沙箱）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 同一会话中混合编排多种 harness 与自定义 YAML agent
- 跨设备会话同步：终端、浏览器、手机、桌面应用
- 策略治理：风险动作审批、花费上限、工具限制
- 多种云沙箱后端（Modal/E2B/Kubernetes/Databricks 等）

## 适用场景

- 让多个 coding agent 在同一任务中协作或互相审查
- 在手机或浏览器上继续终端里运行的 agent 会话
- 为团队的 agent 使用设置审批与花费策略
- 在一次性云沙箱中运行 agent 而不占用本机

## 场景标签

`Agent 框架` `多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: ### The open-source meta-harness for all your AI agents.
> L5: Omnigent is an open-source **meta-harness** that gives you a common orchestration layer over Claude Code, Codex, Cur
> L49: - **🛡️ Govern your agents.** Create

## 星数曲线

```mermaid
xychart-beta
    title "omnigent-ai/omnigent 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 11542 --> 11975
    line [11578, 11584, 11586, 11600, 11619, 11644, 11666, 11683, 11688, 11695, 11709, 11739, 11750, 11761, 11772, 11790, 11805, 11814, 11833, 11848, 11866, 11875, 11889, 11899, 11916, 11925, 11939]
```

2026-11-27 11,578 → 2026-12-26 11,939（+361）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `c3f886422709` · [字段定义](../../DATASET.md)*
