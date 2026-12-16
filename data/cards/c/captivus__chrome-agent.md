# captivus/chrome-agent

⭐ 317 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/captivus/chrome-agent) · [官网](https://pypi.org/project/chrome-agent/) · 个人维护

**让 AI 编码 agent 通过 CDP 直接操作 Chrome 的 CLI**

一个 Python CLI 工具，向 AI 编码 agent 提供对 Chrome DevTools Protocol 的直接访问：发送任意 CDP 命令、订阅事件流，不做协议抽象或 schema 校验，因此能使用已安装 Chrome 支持的全部协议面（包括 chrome-agent 自身发布之后的 新增域）。支持多个 agent 与人类共享同一浏览器实例，各自拥有隔离的事件订阅；提供实例注册表、glob 匹配、虚拟显示器下的 agent 浏览器、会话快照保存/恢复、zsh 补全等运维命令。面向使用 AI agent 做网页调试、自动化与测试的工程师。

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

- 无抽象层直通完整 CDP 协议，跟随运行中的浏览器版本而非自身发布版本
- 多 agent/人类共享同一浏览器，attach 会话间事件订阅相互隔离
- 一次性命令模式（~50-80ms/调用）与持久事件流 attach 模式两条通道
- 会话快照保存/恢复（profile、tabs、cookies、launch flags）与孤儿实例清理

## 适用场景

- 让编码 agent 测试自己的前端代码、检查页面状态
- 调试浏览器自动化流程并观测网络请求事件
- 多个 agent 协同对同一浏览器执行测试，一人浏览同时 agent 监控报错

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: A CLI tool that gives AI coding agents the ability to observe and interact with Chrome browsers via the Chrome DevTo
> L10: Multiple agents and humans can share the same browser simultaneously, each with isolated event subscriptions. One a
> L48: AI coding agents need to see and interact with browsers -- to test their code, debug automation, inspect page state

## 星数曲线

```mermaid
xychart-beta
    title "captivus/chrome-agent 星数(近 8 点)"
    x-axis ["2026-11-17", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-10", "2026-12-15", "2026-12-16"]
    y-axis "stars" 309 --> 318
    line [310, 311, 312, 314, 315, 316, 317, 317]
```

2026-11-17 310 → 2026-12-16 317（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `51d3151beb1d` · [字段定义](../../DATASET.md)*
