# wanghuayu666/LycheePro

⭐ 31 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/wanghuayu666/LycheePro) · 个人维护 · 中文 README

**把多个网页版 AI 聚合到一个窗口并与本地 Agent 协同执行的桌面应用**

基于 Electron 45 的桌面应用（macOS/Windows 安装包），把登录的多个网页版大模型（ChatGPT、Claude、Gemini、Grok、DeepSeek）汇聚到一个窗口对话，每个账号独立浏览器分区。与本地或局域网的执行 Agent（Hermes API Server、ACP 协议 Agent）打通，形成网页 AI 拆单派单、Agent 执行、回传验收的闭环。账号按热/暖/冷分级常驻以控制内存，任务单带一次性任务码防复读。MIT 协议，README 提示自动化网页可能违反服务条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同平台多账号并存，轮询、分组、@ 点名调度，热/暖/冷分级常驻省内存
- 统一消息引擎原生转发五大平台回复，流式逐字输出
- 多 Agent 并行执行，任务码机制自动派单与验收，任务中心可重试
- 通过 Hermes API Server 或 ACP 协议连接本地执行 Agent

## 适用场景

- 在一个窗口里同时使用多个网页版 AI 账号
- 让网页 AI 拆解任务并派给本地 Agent 自动执行和验收
- 管理同一平台的多个账号并按需切换或轮询

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L11: **荔枝Pro** 是 Web AI Router 的升级版：App界面是基于BotArk魔改而来。它把你登录的多个网页版大模型（ChatGPT、Claude、Gemini、Grok、DeepSeek）汇聚到一个窗口里对话，并与本
> L31: ### 4. 连接本地 Agent
> L33: - **DeepSeek Harness 等 ACP Agent**：通过 ACP（Agent Client Protocol）连接，荔枝Pro 以子进程方式启动 Agent，用标准输入输出通信。

## 星数曲线

```mermaid
xychart-beta
    title "wanghuayu666/LycheePro 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1 --> 34
    line [3, 9, 21, 23, 26, 27, 29, 30, 32, 31, 31]
```

2026-12-02 3 → 2026-12-18 31（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `ffccaf46d339` · [字段定义](../../DATASET.md)*
