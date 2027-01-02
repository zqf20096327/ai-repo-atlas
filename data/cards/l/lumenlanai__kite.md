# lumenlanai/kite

⭐ 3 · Go · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/lumenlanai/kite) · [官网](https://kite.lumenlan.com) · 个人维护 · 中文 README

**自托管浏览器控制台：调度多台电脑上的编码智能体**

Kite（云鸢）是一个自托管的智能体开发环境（ADE），由 kite-relay 服务端与各电脑上的 kite-daemon 组成，daemon 主动出站连接 relay，无需公网地址与入站端口。用户在浏览器里以「行动」为单位组织跨天任务：一个主持对话派出多个成员对话在不同电脑并行干活，档案版本只增不改、达成条件逐条核对、运行记录留痕，主持上下文满或换机器时通过续接包交接。智能体经 MCP 工具读写同一份服务端状态，网页终端直接镜像远端 PTY。部署需域名、nginx 与 MySQL。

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

- 主持带多成员的多智能体协作，成员派往不同电脑并行执行
- 换主持/换机器时生成续接包，含目标、进度、交付与交接说明
- 行动与会话的读写暴露为 MCP 工具，关键动作需确认令牌或人工拍板
- 出站连接架构：daemon 主动连 relay，电脑无需公网地址

## 适用场景

- 多台电脑上同时跑 Claude Code/Codex 等会话做一件跨天的活
- 隔天新开对话时直接续接此前的任务上下文与交付状态
- 对智能体的改动走交审流程，逐条核对达成条件后收尾

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L12:  浏览器里用本地编码智能体跑长任务
> L24: 如果你已经在用 Claude Code、Codex 这类编码智能体，同时开几个会话跑一件跨天的活时，事情很容易散掉：窗口切来切去上下文乱了，隔天新开一个对话又得把背景从头交代一遍，活干完了还要挨个翻改动做验收。Kite 是一套自己
> L54: - **支持多家编码智能体**：内置支持多家编码智能体 CLI，如 Claude Code、Codex、OpenCode、GitHub Copilot CLI、Qoder、Kimi Code、DeepSeek Harness 等（

## 星数曲线

```mermaid
xychart-beta
    title "lumenlanai/kite 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `214854cbeeb0` · [字段定义](../../DATASET.md)*
