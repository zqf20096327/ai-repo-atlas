# glitchoff/siora

⭐ 8 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/glitchoff/siora) · [官网](https://sioralabs.com) · 个人维护

**自托管 AI 聊天工作区：持久 agent、BYOK 模型与 MCP 连接器**

以单个 Cloudflare Worker 形式发布的 AI 聊天工作区：每线程一个 Durable Object 的流式聊天，支持 BYOK 模型接入、90+ MCP 连接器、Linux 容器沙箱（Node/Python/无头浏览器）、cron 定时 agent（结果可回传 Telegram/Slack/webhook）以及对话快照发布为可索引页面。无内置计费，模型全部运行在服务端或用户自备的 provider key 上。技术栈为 TanStack Start + Neon Postgres + better-auth，需自建 Cloudflare 资源并运行迁移。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BYOK：连接自备 provider key 并注册自定义模型
- 90+ MCP 连接器目录，含 OAuth、懒加载工具与任务中审批
- 每线程 Linux 容器沙箱与后台任务
- cron→queue→headless 聊天轮的定时 agent 流水线

## 适用场景

- 在 Cloudflare 上自托管一个多模型聊天工作区
- 通过 MCP 连接器让 agent 调用外部工具
- 定时运行 agent 并把结果推送到 Telegram 或 Slack
- 把对话发布为可被搜索引擎索引的分享页面

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L17: Siora is a chat workspace built around persistent agents. You can chat with
> L26: - Bring your own key (BYOK). Connect provider keys and register your own
> L40: - No billing built in. Models run on provider keys configured on the

## 星数曲线

```mermaid
xychart-beta
    title "glitchoff/siora 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 5 --> 9
    line [6, 7, 8, 8]
```

2026-12-20 6 → 2026-12-24 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b5cbc88ba4c3` · [字段定义](../../DATASET.md)*
