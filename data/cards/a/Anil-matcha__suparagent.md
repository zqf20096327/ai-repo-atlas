# Anil-matcha/suparagent

⭐ 7,468 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/Anil-matcha/suparagent) · [官网](https://suparagent.ai) · 个人维护

**给个人/团队用的自托管 AI 协作者工作区：命名 Agent、记忆、例程与审批**

开源工作区应用：创建具名 Agent，各自带职位说明、记忆、例程与隔离工作区，多人格 Agent 可组成团队并由 lead 分派任务。关键机制包括 Ask-first 等审批模式、今日待办视图、任务板与日历、可复用的技能与模板、录制重放。需用户自带引擎（Claude Code/Codex CLI/Gemini CLI/ACP 兼容 CLI 或 OpenAI 兼容 API），不含模型与订阅。桌面版从源码运行（Node.js 22+/uv），也可自托管服务器；托管版为独立产品。自托管服务器与安装器均标注实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 具名 Agent 团队：Chief of Staff 通过对话规划专家分工，lead 委派任务给专员
- 审批模式：Ask first / Accept edits / Plan only，例程永不自动批准动作
- 记忆、例程（定时/webhook/手动）与任务板、日历
- 自带引擎：Claude Code/Codex/Gemini CLI、ACP 兼容 CLI、OpenRouter、OpenAI 兼容 API

## 适用场景

- 让多个 AI 协作者共享项目文件夹完成一份周报并逐步审批
- 把重复流程设为定时例程并逐次复核结果
- 通过自己的 API key/CLI 登录在本地或自托管服务器运行 Agent

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A workspace for AI coworkers.**
> L10: Bring your own engine and provider account. Suparagent does not include a model
> L140: Connect an engine you already use: Claude Code or Codex CLI, Gemini CLI,

## 星数曲线

```mermaid
xychart-beta
    title "Anil-matcha/suparagent 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 7222 --> 7490
    line [7244, 7256, 7262, 7267, 7270, 7275, 7288, 7294, 7298, 7304, 7313, 7325, 7333, 7356, 7362, 7368, 7382, 7389, 7399, 7402, 7411, 7416, 7423, 7429, 7462, 7468, 7468]
```

2026-12-03 7,244 → 2027-01-02 7,468（+224）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `da4b9e1b3a4c` · [字段定义](../../DATASET.md)*
