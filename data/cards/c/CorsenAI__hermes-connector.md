# CorsenAI/hermes-connector

⭐ 36 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/CorsenAI/hermes-connector) · [官网](https://corsenai.github.io/hermes-connector/) · 组织维护

**让 Hermes Agent 接管用户所选 Chrome 标签页的浏览器扩展**

Chrome 浏览器扩展（Manifest V3），通过本地 companion 在 127.0.0.1 回环端口上与本地 Hermes Agent（Desktop/CLI）建立认证连接，把用户明确附加的标签页接入指定 Hermes 会话，支持读取页面、导航、点击、输入、截图与标签页管理，且并发会话相互隔离；未经附加的标签页对 Agent 不可见。扩展与 companion 版本必须严格一致，仅回环通信、无云中继，页面内容发送到用户本地 Hermes 安装。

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

- 用户显式附加标签页后 Hermes 才能读取与控制，作用域精确隔离
- 本地 companion 经 127.0.0.1 回环 HMAC 认证，无云中继/遥测
- 支持读取页面、导航点击输入、截图、标签页管理等浏览器动作
- 多 Chrome profile 与多 Hermes 会话并发时保持身份与路由隔离

## 适用场景

- 让 Hermes Agent 在我已登录的 Chrome 里代为操作网页
- 多项目并行时把不同任务限制在各自的标签页范围内
- 本地运行 Hermes 时避免隐藏自动化浏览器和标签页混淆

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Hermes Connector is an open-source Chrome browser extension for Hermes Agent
> L102: You need a local Hermes Agent installation, desktop Chrome 120 or newer, and the
> L172: A Chrome extension cannot register browser tools directly inside a local Hermes

## 星数曲线

```mermaid
xychart-beta
    title "CorsenAI/hermes-connector 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-26"]
    y-axis "stars" 29 --> 37
    line [30, 31, 32, 33, 34, 35, 36, 36]
```

2026-11-27 30 → 2026-12-26 36（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `9559f4f914c2` · [字段定义](../../DATASET.md)*
