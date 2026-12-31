# wanghuayu666/LycheePro

⭐ 41 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/wanghuayu666/LycheePro) · 个人维护 · 中文 README

**把多个网页版大模型账号聚合到一窗并派单给本地 Agent 的桌面应用**

基于 Electron 45 的桌面应用（macOS/Windows），把用户登录的 ChatGPT、Claude、Gemini、Grok、DeepSeek 网页版汇聚到同一窗口，每账号独立浏览器分区，支持轮询、分组、@ 点名路由，流式转发原网页回复。与本地或局域网执行 Agent（Hermes API Server、ACP 协议 Agent）打通，形成网页 AI 拆解派单、Agent 执行、网页 AI 验收的闭环；带一次性任务码与危险命令确认机制。数据保留本机，不采集凭据；自动化操作官方网页可能违反平台条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五大平台网页账号聚合：多账号独立分区、热/暖/冷分级常驻
- 网页 AI 规划派单 → 本地 Agent 执行 → 网页 AI 验收的闭环
- 通过 Hermes API Server 或 ACP 协议连接执行 Agent
- macOS 与 Windows 安装包由 GitHub Actions 自动构建

## 适用场景

- 在统一界面里使用多个 ChatGPT/Claude/Gemini 账号
- 让网页 AI 把任务派给本地 Agent 自动执行并验收
- 同一平台管理多个账号并按分组轮询发送

## 场景标签

`AI 助手` `浏览器自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L11: **荔枝Pro** 是 Web AI Router 的升级版：App界面是基于BotArk魔改而来。它把你登录的多个网页版大模型（ChatGPT、Claude、Gemini、Grok、DeepSeek）汇聚到一个窗口里对话，并与本
> L26: ### 3. 多 Agent 并行执行与自动验收
> L31: ### 4. 连接本地 Agent

## 星数曲线

```mermaid
xychart-beta
    title "wanghuayu666/LycheePro 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 45
    line [3, 9, 21, 23, 26, 27, 29, 30, 32, 31, 30, 36, 38, 41, 42, 41, 41]
```

2026-12-02 3 → 2026-12-31 41（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `111411b95071` · [字段定义](../../DATASET.md)*
