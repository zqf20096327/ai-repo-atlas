# citizenhicks/mobius

⭐ 616 · Rust · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/citizenhicks/mobius) · [官网](https://mobius.thinkingsand.dev) · 个人维护

**给 coding agent 开发者的前端中立 Rust 运行时框架**

由四个包组成：Rust agent 框架 crate（session 与模型/工具循环，可插拔模型、沙箱、存储与能力）、自托管 gateway 服务、终端客户端与原生 macOS 应用。gateway 承载文件、命令、凭据与会话，客户端渲染同一事件流，可多设备配对续聊。Bot 定义可复用 agent 配置，命令在 Seatbelt/Bubblewrap 沙箱执行并有审批策略；MCP 与 app connector 尚未支持。Apache-2.0 许可，标注为 Prod preview。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 前端中立的 Rust 框架：实现 Model/Middleware/CheckpointStore/SandboxBackend 接口组合 agent
- 自托管 gateway 支持多设备配对、Bot、定时 Routine 与子代理
- 沙箱执行（macOS Seatbelt / Linux Bubblewrap）加 Bot 审批策略
- 内置多 provider 接入及任何 OpenAI Responses API 端点

## 适用场景

- 用 Rust 构建自己的 coding agent 或前端
- 在终端与 Mac 间同机或远程续接同一 agent 会话
- 为多个客户端托管 agent 并安排定时任务

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5:  An open-source runtime for coding agents.
> L22: |`mobius`|`crates/mobius/`|The agent framework: one session and its model and tool loop, with pluggable models, san

## 星数曲线

```mermaid
xychart-beta
    title "citizenhicks/mobius 星数(近 25 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 458 --> 657
    line [474, 508, 523, 534, 546, 563, 594, 614, 624, 580, 607, 641, 640, 638, 632, 631, 629, 628, 626, 624, 622, 620, 619, 616, 616]
```

2026-11-10 474 → 2026-12-09 616（+142）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `5ebd8603e0dd` · [字段定义](../../DATASET.md)*
