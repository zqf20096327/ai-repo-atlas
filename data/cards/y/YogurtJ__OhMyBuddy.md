# YogurtJ/OhMyBuddy

⭐ 100 · JavaScript · ISC · 推送 2026-12-30 · [GitHub](https://github.com/YogurtJ/OhMyBuddy) · [官网](https://github.com/YogurtJ/OhMyBuddy#readme) · 个人维护 · 中文 README

**自托管的个人 AI 助理：跨设备访问、可记忆、可接入微信**

一个自托管的 Web 应用，把 Pi coding agent 包装成可从任意浏览器、平板、手机或微信访问的个人 AI 助理。提供两侧能力：Buddy 个人助理（持久记忆、笔记本、可查改的记忆回执、主动消息）与 Workspace 编码工作区（线程、工具调用流、diff、子代理、定时任务）。会话使用 Pi 原生 JSONL 文件，与 Pi CLI 兼容。运行需 Node.js 22.x、bash 与 ripgrep，无需前端构建步骤或 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | ISC |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Pi coding agent，会话以 Pi 原生 JSONL 存储，兼容 Pi CLI
- 持久记忆与笔记本以回执形式可见、可编辑、可撤销
- 支持子代理并行、cron 定时任务、MCP 服务器与 Pi 扩展管理
- 可选微信连接器，通过 QR 登录绑定 ClawBot 机器人身份

## 适用场景

- 在自己电脑上运行一个使用自有 API key、跨会话记住我的助理
- 在工位启动长任务后用手机或微信跟进进度
- 用微信发消息让家里电脑上的 agent 办事并回传文件
- 把聊天、agent、定时任务和媒体生成集中到一个工具里

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L26: OhMyBuddy is a self-hosted web app that turns the Pi coding agent into a personal AI assistant you can reach from a
> L7: An open-source personal AI agent with a full coding-agent workspace, built on the Pi coding agent.

## 星数曲线

```mermaid
xychart-beta
    title "YogurtJ/OhMyBuddy 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-30", "2026-12-31"]
    y-axis "stars" 83 --> 101
    line [84, 86, 87, 88, 90, 91, 92, 93, 94, 95, 96, 98, 100]
```

2026-12-02 84 → 2026-12-31 100（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `1b1a18c92b15` · [字段定义](../../DATASET.md)*
