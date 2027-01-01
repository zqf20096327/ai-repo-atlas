# shroomgaze/muse-app

⭐ 41 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/shroomgaze/muse-app) · [官网](https://www.npmjs.com/package/muse-app) · 个人维护

**把 Muse 网页 agent 接入各开发环境的网关与前端**

muse-app 将个人 Muse 网页 agent 接入多种编程环境：提供 Pi 与 OpenCode 原生 provider、供 Antigravity 与 MCP 客户端委托的接口、一个 OpenAI 兼容本地网关，以及 CLI 与管理面板。零 npm 依赖，Node.js 22+，会话与账号状态存于 SQLite，面板管理账号、配额路由与使用记录。项目声明为非官方，依赖 Muse 网页内部协议与登录 cookie，协议变更可能导致失效；仅暴露单一模型 muse-spark-1.3。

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

- OpenAI 兼容网关支持 tools/tool_calls、JSON schema 结构化输出与流式
- Pi/OpenCode 原生 provider、MCP server 与 CLI 多种接入方式
- SQLite 存储的侧聊会话管理：增量轮次、空闲过期、账号亲和与自愈
- 多 Muse 账号的配额感知路由与 LRU 轮换，附管理面板

## 适用场景

- 在 Pi 或 OpenCode 中把 Muse 当作模型使用
- 从 Antigravity 或任意 MCP 客户端委托任务给 Muse
- 用 OpenAI 兼容客户端通过本地网关调用 Muse
- 用 CLI 在终端或脚本中向 Muse 提问并流式输出

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: Coding agents can read, edit, and run, not just chat. Use **Pi** and **OpenCode** as native providers with no gatewa
> L70: |Use Muse in OpenBot, Hermes, or another OpenAI-compatible app|**Gateway**|Keep the gateway running with `muse-app`
> L100: Open `http://127.0.0.1:18765/admin` while the gateway is serving.

## 星数曲线

```mermaid
xychart-beta
    title "shroomgaze/muse-app 星数(近 7 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 4 --> 44
    line [7, 10, 13, 15, 23, 34, 41]
```

2026-12-25 7 → 2027-01-01 41（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `de14bebaa884` · [字段定义](../../DATASET.md)*
