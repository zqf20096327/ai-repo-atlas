# Melitra/melitra-client

⭐ 9 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Melitra/melitra-client) · [官网](https://www.melitra.com) · 组织维护

**把专家判断接入终端与编码助手的 CLI/SDK**

Melitra 的客户端工具，提供 CLI 与 Python SDK，用于在开发流程中调用 Multi（把人的判断引入决策的服务）：从终端、编码助手或 Python 应用向 ChiefTechnicalMulti 等模板提问，或用自己过去的决策样本构建 Multi。通过 `melitra connect claude/codex` 安装 hook，将 Multi 带入 Claude Code/Codex 会话；支持本地预览问题（零 credit）、多 Multi 切换与断开。每次提问消耗账户 credit，需浏览器登录；Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 与 Python SDK 两种调用方式（multi(...).ask(...)）
- 通过 hook 集成 Claude Code 与 Codex，支持手动参与模式
- melitra build 从既有决策样本构建自定义 Multi
- ask --preview-only 本地预览问题，不消耗 credit

## 适用场景

- 在 Claude Code 会话中让 Multi 对编码 agent 的方案给出工程评审
- 从终端向托管模板提问架构决策问题
- 用自己过去的决策示例训练可复用的判断型 Multi

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L1: # Melitra Client — CLI and Python SDK
> L3: A **Melitra Multi** brings a person’s judgment into a decision. Use Multis from your terminal, coding assistant, or 
> L46: **3. Bring a Multi into Claude Code.** In the project where you want advice, run the commands below. Connect asks p

## 星数曲线

```mermaid
xychart-beta
    title "Melitra/melitra-client 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-24"]
    y-axis "stars" 3 --> 10
    line [4, 9, 9]
```

2026-12-17 4 → 2026-12-24 9（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `7d9d60beecfb` · [字段定义](../../DATASET.md)*
