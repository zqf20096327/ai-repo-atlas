# dialectforge/FlowState

⭐ 24 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/dialectforge/FlowState) · 个人维护

**给 AI 应用提供本地共享项目记忆的 MCP 服务器**

FlowState 是一个本地运行的 MCP 服务器，为多个 AI 应用（Claude、ChatGPT、Cursor、Grok 等 MCP 客户端）提供同一份项目记忆，内容包括 todos、变更、决策、问题与经验记录；每个 AI 开工时读取简报，工作中写入记录，后续会话或应用从中续接。数据存于本机单个 SQLite 文件，默认不上传；提供可选的 GitHub 私库备份、Cloudflare Tunnel 远程访问与可选 relay。内置多 agent 并发时的 todo 认领机制与决策冲突标记，冲突由用户在审查队列裁决。通过 PyPI 安装或 git clone 配置脚本部署，另提供付费托管版 FlowState Hosted。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 SQLite 存储，数据留在用户机器上（MIT 许可）
- 多个 AI 应用同时读写同一份项目记忆
- 多 agent 并发时 todo 认领（claim）与冲突标记机制
- 可选备份/远程访问：GitHub 私库、Cloudflare Tunnel、relay

## 适用场景

- 在 Claude、ChatGPT、Cursor 之间共享项目上下文，避免每次重复说明
- 多个 AI agent 同时开发同一项目时协调 todo 与决策
- 手机上远程查看项目简报与待审查的冲突

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: FlowState is a local MCP server. It gives every AI app you
> L21: Everything lives in one SQLite file on your computer. Your memory is not sent anywhere unless you
> L31: Claude, ChatGPT, Cursor and Grok can all use FlowState at once, on your computer, across your network, or from your

## 星数曲线

```mermaid
xychart-beta
    title "dialectforge/FlowState 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-30", "2026-12-04", "2026-12-22"]
    y-axis "stars" 21 --> 25
    line [22, 23, 24, 24]
```

2026-11-23 22 → 2026-12-22 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `252b7660b4d3` · [字段定义](../../DATASET.md)*
