# captivus/chrome-agent

⭐ 319 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/captivus/chrome-agent) · [官网](https://pypi.org/project/chrome-agent/) · 个人维护

**让 AI 编码代理通过 CDP 直接操作 Chrome 的 CLI**

Python 编写的 CLI 工具，将 Chrome DevTools Protocol 完整暴露给 AI 编码代理：不经抽象层与打包 schema，直接转发命令并流式返回订阅事件，因此可使用已安装 Chrome 支持的全部协议域。支持多代理与人类共享同一浏览器，各订阅者事件相互隔离；提供一次性命令与持久 attach 两种通道、实例 glob 匹配、虚拟显示托管、会话快照保存/恢复及 zsh 补全。安装依赖 uv，运行需系统已装 Chrome 或 Chromium，依赖 websockets/cryptography/keyring。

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

- 无抽象层直通完整 CDP 协议，跟随已装 Chrome 的协议面而非工具自身版本
- 多代理/人类共享浏览器，事件订阅相互隔离
- 一次性命令与持久 attach 双通道，事件以 JSON lines 输出
- 实例快照保存/恢复与虚拟显示托管

## 适用场景

- 让 AI 编码代理测试自己写的网页代码并检查页面状态
- 代理调试浏览器自动化流程、观察网络流量
- 多代理协作对同一浏览器运行测试套件
- 人正常浏览网页，代理在旁监视报错

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: A CLI tool that gives AI coding agents the ability to observe and interact with Chrome browsers via the Chrome DevTo
> L48: AI coding agents need to see and interact with browsers -- to test their code, debug automation, inspect page state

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1c5e6b77edc2` · [字段定义](../../DATASET.md)*
