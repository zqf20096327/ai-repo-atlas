# captivus/chrome-agent

⭐ 319 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/captivus/chrome-agent) · [官网](https://pypi.org/project/chrome-agent/) · 个人维护

**让 AI 编码智能体通过 CDP 直接操作 Chrome 的 CLI**

Python 编写的命令行工具，为 AI 编码智能体提供 Chrome DevTools Protocol 的直接访问：不经 MCP 服务器或抽象层，将命令与参数直接发给 Chrome 并流式回传订阅事件。支持多智能体与人类共享同一浏览器，各自持有隔离的事件订阅；提供一次性命令模式与持久 attach 模式，另含实例命名与 glob 匹配、会话快照保存/恢复、虚拟显示托管、zsh 补全等运维命令。依赖系统已安装的 Chrome/Chromium，无 Playwright。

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

- 无抽象层直接访问完整 CDP 协议（命令、事件、全部域）
- 多参与者共享浏览器，各 attach 会话事件订阅相互隔离
- 协议方法与事件从运行中的浏览器实时读取，不依赖打包的 schema
- 会话快照保存/恢复、虚拟显示托管与孤儿实例清理

## 适用场景

- 让 AI 编码智能体测试自己写的代码、调试浏览器自动化
- 多智能体协作：一个驱动浏览器、另一个观察网络流量
- 人工浏览的同时让智能体监听页面错误
- 对单个浏览器运行多智能体协调的测试套件

## 场景标签

`浏览器自动化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L8: A CLI tool that gives AI coding agents the ability to observe and interact with Chrome browsers via the Chrome DevTo
> L48: AI coding agents need to see and interact with browsers -- to test their code, debug automation, inspect page state
> L77: Requires Google Chrome or Chromium installed on the system. Runtime dependencies are `websockets`, plus `cryptograp

## 星数曲线

```mermaid
xychart-beta
    title "captivus/chrome-agent 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 309 --> 320
    line [310, 311, 312, 314, 315, 316, 317, 318, 317, 318, 319, 319]
```

2026-11-25 310 → 2026-12-24 319（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3fab6e24d2dc` · [字段定义](../../DATASET.md)*
