# captivus/chrome-agent

⭐ 318 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/captivus/chrome-agent) · [官网](https://pypi.org/project/chrome-agent/) · 个人维护

**让 AI 编码代理通过 CDP 直接操作 Chrome 的 CLI**

一个 Python CLI 工具，向 AI 编码代理提供 Chrome DevTools Protocol 的直接访问：不加抽象层，把方法名和参数原样发送给运行中的 Chrome 并流式返回订阅事件，因此覆盖浏览器当前支持的完整协议面。支持多个代理与人类共享同一浏览器实例，各自持有隔离的事件订阅；提供一次性命令与持久 attach 两种通道，并带实例注册表、glob 匹配、虚拟显示托管、会话快照恢复与 zsh 补全。安装用 uv，要求系统已装 Chrome/Chromium。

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

- 无抽象层直连 CDP，支持浏览器当前版本的全部命令、事件与域
- 多代理/人类共享同一浏览器，事件订阅彼此隔离
- 一次性命令与 attach 事件流两种通道
- 代理会话浏览器托管在虚拟显示，支持实例保存/恢复与孤儿清理

## 适用场景

- 让 AI 编码代理测试自己写的前端代码并检查页面状态
- 调试浏览器自动化脚本、观察网络流量与报错
- 多个代理协同对同一浏览器执行测试
- 人工浏览的同时让代理在后台监听页面事件

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: A CLI tool that gives AI coding agents the ability to observe and interact with Chrome browsers via the Chrome DevTo
> L10: Multiple agents and humans can share the same browser simultaneously, each with isolated event subscriptions. One a
> L48: AI coding agents need to see and interact with browsers -- to test their code, debug automation, inspect page state

## 星数曲线

```mermaid
xychart-beta
    title "captivus/chrome-agent 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 309 --> 319
    line [310, 311, 312, 314, 315, 316, 317, 318, 317, 318, 318]
```

2026-11-22 310 → 2026-12-21 318（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2267d80770b8` · [字段定义](../../DATASET.md)*
