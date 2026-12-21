# meawoppl/agent-portal

⭐ 21 · Rust · 推送 2026-12-19 · [GitHub](https://github.com/meawoppl/agent-portal) · [官网](https://txcl.io) · 个人维护

**在自有机器上运行编码 agent 并从浏览器统一管理会话**

在每个开发机上部署常驻 daemon，连接自托管或托管的 portal 服务器，为每台机器上的 agent 会话提供可在手机、平板、桌面浏览器访问的实时 Web UI。支持 Claude Code、OpenAI Codex 与 Meta Muse Code 三种 agent CLI，各配专属渲染器；会话输出实时流式传输，断线后从水位线恢复且消息带幂等键防重复。提供端口转发、会话间消息与工作队列、cron 式定时任务、按 turn 的 token/成本指标、权限卡片式交互，插件以独立仓库形式按机器安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持三种 agent CLI，各自有协议专属渲染器与会话导入/恢复
- 断线重连不丢 transcript，web 输入带幂等键
- 端口转发带存活状态芯片、内嵌预览与默认私有令牌保护
- 会话间消息/工作队列与 cron 定时任务复用同一会话上下文

## 适用场景

- 在手机上接续工作站上正在运行的编码 agent 会话
- 把终端或 IDE 里已在跑的 agent 会话接入统一面板
- 让一个 agent 写代码、另一个 agent 审查，通过会话间消息协作
- 为夜间审查等重复任务配置定时运行的 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Agent Portal puts a persistent daemon on each of your computers, connects it to
> L15: Supported agents: **Claude Code**, **OpenAI Codex**, and **Meta Muse Code**
> L87: - **Three agent CLIs**, each with a renderer that speaks its own protocol:

## 星数曲线

```mermaid
xychart-beta
    title "meawoppl/agent-portal 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-02", "2026-12-12", "2026-12-13", "2026-12-21"]
    y-axis "stars" 17 --> 22
    line [19, 18, 19, 20, 21, 21]
```

2026-11-22 19 → 2026-12-21 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `52770fa2d53b` · [字段定义](../../DATASET.md)*
