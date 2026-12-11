# duzhenxun/pop-agent

⭐ 168 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/duzhenxun/pop-agent) · [官网](https://pop.xs25.cn/) · 个人维护 · 中文 README

**本地 web UI，让你查看并介入编码 agent 的运行过程**

PopAgent 是一个运行在本地的编码 agent 前端：读取 pi、Codex、Claude Code、OpenCode、DeepSeek Harness 等引擎的原生会话文件（JSONL），在网页中展示思考块、工具调用、变更文件、token 与成本，并支持回合中途打断纠正。提供语音输入/TTS、cron 定时任务、macOS 无障碍树驱动的电脑控制、任务画布、Web Push 推送与局域网远程访问。会话不落数据库、不需账号；macOS 提供 .dmg，其余平台 npm 安装（Node ≥ 22.19），Linux 编译 node-pty 需 make/g++/python3。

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

- 以原生 SDK/JSON-RPC/ACP 接入 5 种引擎，能力矩阵控制 UI 按钮
- 回合中途打断纠正（steering），会话保持引擎自身文件
- 本地语音识别/TTS、cron 定时任务、Web Push 无第三方服务
- 读取 macOS 无障碍元素树的电脑控制

## 适用场景

- 在网页里查看编码 agent 的思考与工具调用过程并中途纠正
- 手机远程查看/操作本机编码 agent 会话
- 定时无人值守运行 agent 任务并接收推送

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: **What it is**: a front end that lays an agent's *process* open — thinking blocks, tool calls, changed files, token
> L21: **What it isn't**: not another agent engine, and not a SaaS that moves your sessions to the cloud. It doesn't rewri
> L96: |Engine|How it's wired|Notes|

## 星数曲线

```mermaid
xychart-beta
    title "duzhenxun/pop-agent 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 150 --> 169
    line [151, 158, 163, 164, 165, 166, 167, 168, 168]
```

2026-11-28 151 → 2026-12-11 168（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `47b307d6adc6` · [字段定义](../../DATASET.md)*
