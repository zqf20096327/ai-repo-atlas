# captivus/chrome-agent

⭐ 320 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/captivus/chrome-agent) · [官网](https://pypi.org/project/chrome-agent/) · 个人维护

**让 AI 编码代理通过 CDP 直接观察与操作 Chrome 的 CLI**

一个 Python 编写的 CLI 工具，将 Chrome DevTools Protocol 直接暴露给 AI 编码代理：代理可发送任意 CDP 命令、订阅事件、启动/停止浏览器实例。不做协议抽象层，CLI 把方法名与参数原样转发给 Chrome，因此支持的命令范围随所装 Chrome 版本变化。支持多代理与人类共享同一浏览器，各订阅互相隔离；提供一次性命令与持久 attach 两种通道、实例 glob 匹配、会话快照恢复、zsh 补全。需系统已装 Chrome/Chromium。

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

- 完整 CDP 协议直通，不依赖打包的 schema 快照
- 多代理/人类共享同一浏览器，事件订阅彼此隔离
- 一次性命令与 attach 持久事件流两种交互通道
- 会话快照保存与按原名/端口恢复

## 适用场景

- 让编码代理测试自己写的网页代码并观察页面状态
- 代理后台监听网络事件，同时人类正常浏览
- 多个代理在同一浏览器上协同执行测试套件

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: A CLI tool that gives AI coding agents the ability to observe and interact with Chrome browsers via the Chrome DevTo
> L48: AI coding agents need to see and interact with browsers -- to test their code, debug automation, inspect page state
> L10: Multiple agents and humans can share the same browser simultaneously, each with isolated event subscriptions. One a

## 星数曲线

```mermaid
xychart-beta
    title "captivus/chrome-agent 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 310 --> 321
    line [311, 312, 314, 315, 316, 317, 318, 317, 318, 319, 320, 320]
```

2026-11-27 311 → 2026-12-26 320（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a34e6c5207ff` · [字段定义](../../DATASET.md)*
