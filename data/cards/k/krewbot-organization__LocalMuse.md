# krewbot-organization/LocalMuse

⭐ 38 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/krewbot-organization/LocalMuse) · [官网](https://krewbot.com) · 组织维护

**开源个人 AI 代理：Mac+iPhone 本地运行，管理邮件日历与浏览器**

Mac 上运行的个人代理应用，连接收件箱、日历与浏览器，在后台执行任务并在 Mac 或 iPhone 上请求用户批准。提供 Markdown 记忆库（可编辑、可查 Git 历史）、Feed/To-do 后台检查、Chrome 浏览器操作（computer use）、MCP 工具扩展与自建 Spaces。模型可本地推理（Apple silicon，需 macOS 14+）、复用 Claude/ChatGPT 订阅、API key 或 OpenAI 兼容端点。Mac 应用自带服务器；也支持 Docker 自托管于 Linux 或源码构建（需 Xcode、Bun、Go 等工具链）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 连接 Gmail/Microsoft 365/iCloud/IMAP 的邮件与日历代理，操作前请求批准
- Markdown 记忆库 + Feed/To-do 后台监测
- 浏览器 computer use：使用已登录 Chrome 会话并旁观/接管
- 按内存档位推荐本地模型，支持 llama.cpp/MLX 引擎

## 适用场景

- 让代理跨邮件和日历核对行程并起草回复
- 在浏览器中代订餐或办理事务，逐步审批
- 无订阅情况下在 Apple silicon Mac 上完全本地运行代理

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  KrewBot connects your inbox, calendar and browser in one personal agent. It remembers your preferences,
> L102: |An Apple silicon Mac|Run on this Mac for local inference without an AI account|
> L187: - **The agent runs in an engine** (Claude Agent SDK or OpenCode) with KrewBot's tools over MCP.

## 星数曲线

```mermaid
xychart-beta
    title "krewbot-organization/LocalMuse 星数(近 17 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-28", "2027-01-01"]
    y-axis "stars" 2 --> 41
    line [5, 7, 5, 7, 8, 13, 20, 22, 30, 31, 30, 32, 33, 36, 37, 38, 38]
```

2026-12-05 5 → 2027-01-01 38（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c86f25ea1a7e` · [字段定义](../../DATASET.md)*
