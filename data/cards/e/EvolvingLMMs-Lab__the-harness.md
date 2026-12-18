# EvolvingLMMs-Lab/the-harness

⭐ 232 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/EvolvingLMMs-Lab/the-harness) · [官网](https://ghostbot.lmms-lab.com) · 组织维护 · 中文 README

**驻留本机的自治 agent 框架：记忆、技能与本地自动化**

LMMs-Lab 开发的自治 agent 运行框架，核心是四层架构：语言模型按需推理、本地程序与自测技能执行重复任务、Git 支持的行为树反应层零 token 处理事件、worker 执行的安全层。Ghost Bot 身份具有持久记忆（本地 Markdown 与 Git 文件），支持事件驱动自动化、自主日程与技能自建。可通过 Claude Code、Codex 等 coding agent 或任意云端/本地 LLM 驱动，提供桌面安装包与 npm/pip/uv 安装的 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四层架构：按需调用语言模型，重复任务编译为 0-token 本地规则
- 持久记忆以本地 Markdown 与 Git 文件存储，可随时切换模型
- 四类硬边界防护：权限、显式批准、每日预算上限、桌面让渡
- 以 MCP server 或 ACP agent 形式接入编辑器与应用

## 适用场景

- 让 agent 驻留本机处理仓库、桌面与频道事件
- 在现有 Claude Code/Codex 套餐下运行自动化任务
- 将 agent 接入飞书、QQ、Discord、Slack 等聊天渠道
- 编辑器（如 Zed）中通过 ACP 使用该 agent

## 场景标签

`Agent 框架` `Agent 记忆` `浏览器自动化` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L16:  Ghost Bot on The Harness : persistent memory, self-built skills, and local automation with Claude Code , Codex , o
> L56: - **`0 API keys` needed with coding agents:** Delegate to or run under Claude Code, Codex, Cursor, Gemini CLI, or A
> L57: - **`1` lightweight core dependency:** `src/harness` stays standard-library Python 3.11 (`+ agent-space-protocol`);

## 星数曲线

```mermaid
xychart-beta
    title "EvolvingLMMs-Lab/the-harness 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 190 --> 235
    line [193, 209, 210, 216, 221, 227, 232]
```

2026-12-10 193 → 2026-12-18 232（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6cef455e2482` · [字段定义](../../DATASET.md)*
