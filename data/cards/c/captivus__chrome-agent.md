# captivus/chrome-agent

⭐ 316 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/captivus/chrome-agent) · [官网](https://pypi.org/project/chrome-agent/) · 个人维护

**让 AI 编码代理直接操作 Chrome DevTools 协议的 CLI**

chrome-agent 是一个 Python CLI，为 AI 编码代理提供对 Chrome DevTools Protocol 的直接访问：不加抽象层，把任意 CDP 命令与事件透传给运行中的 Chrome。支持多代理与人类共享同一浏览器实例，每个参与者拥有隔离的事件订阅。提供一次性命令模式（发送单条 CDP 命令）与 attach 模式（持久连接流式输出事件 JSON 行），并带实例注册表、glob 匹配、会话快照保存/恢复、虚拟显示托管等运维命令。通过 uv 从 PyPI 安装，运行依赖 websockets、cryptography、keyring，且系统需已安装 Chrome 或 Chromium。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完整 CDP 协议直通：不校验捆绑 schema，支持安装后新增的 Chrome 协议域
- 多参与者共享浏览器，事件订阅彼此隔离
- 一次性命令与 attach 事件流双通道模式
- 会话快照（profile/标签/cookies/启动参数）的保存与恢复

## 适用场景

- 让 AI 编码代理测试和调试自己写的网页代码
- 人工浏览网页的同时让代理监控错误或网络事件
- 多个代理协调对同一浏览器运行测试套件
- 检查页面状态并截图做快速排查

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: A CLI tool that gives AI coding agents the ability to observe and interact with Chrome browsers via the Chrome DevTo
> L48: AI coding agents need to see and interact with browsers -- to test their code, debug automation, inspect page state

## 星数曲线

```mermaid
xychart-beta
    title "captivus/chrome-agent 星数(近 7 点)"
    x-axis ["2026-11-16", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-10", "2026-12-12"]
    y-axis "stars" 309 --> 317
    line [310, 311, 312, 314, 315, 316, 316]
```

2026-11-16 310 → 2026-12-12 316（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ce333edb770b` · [字段定义](../../DATASET.md)*
