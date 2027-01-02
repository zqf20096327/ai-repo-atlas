# EvolvingLMMs-Lab/the-harness

⭐ 261 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/EvolvingLMMs-Lab/the-harness) · [官网](https://ghostbot.lmms-lab.com) · 组织维护 · 中文 README

**常驻自主 agent 运行框架：本地记忆与技能，按事件驱动运行**

由 LMMs-Lab 维护的自主 agent 框架，Ghost Bot 运行其上。核心机制是四层架构：共享 tick 协调语言模型、本地程序与技能、Git 支持的行为树反应层、worker 强制的安全层；重复事件优先走本地规则与自测技能，仅在需要判断时调用语言模型。安全层包括按文件夹/频道的读写权限、使用用户权限前的显式批准、每日预算上限与桌面控制时立即让出鼠标键盘。提供桌面安装包（捆绑 Python 与 CLI）及 npm/pip 安装方式，支持 ACP/MCP 接入。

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

- 已知事件走 0-token 本地反应层，仅在需要新判断时唤醒语言模型
- 凭 Claude Code/Codex/Gemini CLI 现有登录即可运行，无需 API key
- 四层架构含安全层：权限边界、显式批准、每日预算、桌面让出
- 以包形式扩展能力：浏览器、桌面控制、GitHub、飞书、QQ 等 25 个官方包

## 适用场景

- 让常驻 agent 处理本地桌面与文件自动化任务
- 将 GitHub 通知、飞书/QQ/Slack 消息作为事件交给 agent 跟进
- 通过 MCP/ACP 把 agent 接入 Zed 等编辑器或其他客户端

## 场景标签

`Agent 框架` `Agent 记忆` `浏览器自动化` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L16:  Ghost Bot on The Harness : persistent memory, self-built skills, and local automation with Claude Code , Codex , o
> L57: - **`1` lightweight core dependency:** `src/harness` stays standard-library Python 3.11 (`+ agent-space-protocol`);

## 星数曲线

```mermaid
xychart-beta
    title "EvolvingLMMs-Lab/the-harness 星数(近 18 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 187 --> 267
    line [193, 209, 210, 216, 221, 227, 232, 233, 235, 237, 238, 245, 250, 255, 256, 260, 261, 261]
```

2026-12-10 193 → 2027-01-02 261（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `441b1568ac60` · [字段定义](../../DATASET.md)*
