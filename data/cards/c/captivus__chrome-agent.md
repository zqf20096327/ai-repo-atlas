# captivus/chrome-agent

⭐ 320 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/captivus/chrome-agent) · [官网](https://pypi.org/project/chrome-agent/) · 个人维护

**让 AI 编码 agent 通过 CDP 直接操作 Chrome 的 CLI**

chrome-agent 是一个 Python CLI，通过 Chrome DevTools Protocol 让 AI 编码 agent 观察和操作 Chrome 浏览器：一次性命令模式发送单条 CDP 命令并打印 JSON 响应，attach 模式以持久连接流式输出事件，且各会话事件订阅相互隔离，支持多 agent 与人类共享同一浏览器实例。不设抽象层与协议子集，方法名与参数直传浏览器，可调用已安装 Chrome 支持的全部协议面。提供实例管理（launch/status/stop/save/restore）、glob 匹配、zsh 补全与虚拟显示下的 agent 专用浏览器。依赖系统已安装 Chrome/Chromium。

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

- 直接访问完整 CDP 协议，不做抽象层或能力子集
- 多 agent/人类共享同一浏览器，事件订阅隔离
- 跟踪运行中的浏览器而非自带版本，协议缓存按浏览器版本管理
- 会话快照保存/恢复、虚拟显示托管、孤儿实例清理

## 适用场景

- 让 AI 编码 agent 测试自己写的代码并检查页面状态
- 一个 agent 驱动浏览器、另一个观察网络流量
- 自动化调试时排查页面报错
- 多个 agent 对同一浏览器协调执行测试套件

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: A CLI tool that gives AI coding agents the ability to observe and interact with Chrome browsers via the Chrome DevTo
> L48: AI coding agents need to see and interact with browsers -- to test their code, debug automation, inspect page state

## 星数曲线

```mermaid
xychart-beta
    title "captivus/chrome-agent 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-25", "2027-01-02"]
    y-axis "stars" 314 --> 321
    line [315, 316, 317, 318, 317, 318, 319, 320, 320]
```

2026-12-04 315 → 2027-01-02 320（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `999e02a7cbeb` · [字段定义](../../DATASET.md)*
