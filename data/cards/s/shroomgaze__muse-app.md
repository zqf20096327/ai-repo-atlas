# shroomgaze/muse-app

⭐ 47 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/shroomgaze/muse-app) · [官网](https://www.npmjs.com/package/muse-app) · 个人维护

**在任何 agent 客户端中使用个人 Muse 账号的接入层**

将 Muse 网页版 agent 接入多种使用途径的工具：以 Pi 与 OpenCode 原生 provider 运行、供 Antigravity 与任意 MCP 客户端委托任务、通过本地 OpenAI 兼容网关服务 OpenBot/Hermes 等，另提供 CLI 与管理仪表盘。零依赖，状态存于 SQLite；网关还暴露图像/视频生成端点。为非官方项目，依赖 Muse 网页协议与登录 cookie，协议变更即失效，建议使用专用账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Pi/OpenCode 原生 provider、MCP 服务器与 OpenAI 兼容网关多种接入方式
- OpenAI 兼容的图像生成、图像编辑与异步视频任务端点
- 会话以 side chat 管理：增量轮次、缓存过期、上下文溢出转附件
- 管理仪表盘含账号、连接、活动日志（CSV 导出）与设置页

## 适用场景

- 在终端或脚本中调用个人 Muse 账号提问
- 把 Muse 作为模型接入 OpenCode/Pi 等 coding agent
- 让 OpenAI 兼容的客户端通过本地网关使用 Muse

## 场景标签

`模型网关` `图像生成` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L7: Coding agents can read, edit, and run, not just chat. Use **Pi** and **OpenCode** as native providers with no gatewa
> L99: clients spawn the MCP server on demand. Only OpenAI-compatible clients need the
> L90: |Use Muse in OpenBot, Hermes, or another OpenAI-compatible app|**Gateway**|Keep the gateway running with `muse-app`

## 星数曲线

```mermaid
xychart-beta
    title "shroomgaze/muse-app 星数(近 8 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 44
    line [7, 10, 13, 15, 23, 34, 41, 41]
```

2026-12-25 7 → 2027-01-02 41（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `9dbd45df8d5e` · [字段定义](../../DATASET.md)*
