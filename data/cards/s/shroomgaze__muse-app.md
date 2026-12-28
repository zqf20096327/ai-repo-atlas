# shroomgaze/muse-app

⭐ 15 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/shroomgaze/muse-app) · [官网](https://www.npmjs.com/package/muse-app) · 个人维护

**在任意 agent 前端接入 Muse 账号的网关与多前端工具**

非官方的 Node.js 工具，把 Muse web agent 的账号以 Pi/OpenCode 原生 provider、Antigravity/MCP 客户端任务委派、OpenAI 兼容网关和 CLI 多种方式暴露出去，工具调用真实执行。零依赖，SQLite 持久化会话与账号，配带密码登录的管理面板（账户管理、配额感知轮换、请求日志、API key 管理）。登录依赖 Muse 网页 cookie（hatch_sess），内部协议变更可能导致失效，README 建议使用专用账号。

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

- 五种接入路径：CLI、Pi/OpenCode 原生 provider、Antigravity/MCP、OpenAI 兼容网关
- SQLite 管理多账号与 side-chat 会话，配额感知路由与 LRU 轮换
- 支持 OpenAI tools/tool_calls、json_schema 结构化输出与流式 SSE
- 零依赖、管理面板覆盖账户/连接/活动/设置五页

## 适用场景

- 在 Pi 或 OpenCode 中把 Muse 当作模型使用
- 让 OpenBot、Hermes 等兼容 OpenAI API 的应用走本地网关调用 Muse
- 从终端脚本流式向 Muse 提问并保存输出
- 在面板里集中管理多个 Muse 账号与配额

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: Coding agents can read, edit, and run, not just chat. Use **Pi** and **OpenCode** as native providers with no gatewa
> L30: npm install -g muse-app
> L66: |Use Muse in OpenBot, Hermes, or another OpenAI-compatible app|**Gateway**|Keep the gateway running with `muse-app`

## 星数曲线

```mermaid
xychart-beta
    title "shroomgaze/muse-app 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 6 --> 16
    line [7, 10, 13, 15]
```

2026-12-25 7 → 2026-12-28 15（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0b3099a79404` · [字段定义](../../DATASET.md)*
