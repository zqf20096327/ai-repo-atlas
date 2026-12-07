# HaseebKhalid1507/SynapsCLI

⭐ 64 · Rust · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/HaseebKhalid1507/SynapsCLI) · 个人维护

**给开发者的终端 AI agent 运行时：并行编排与自主监督**

用 Rust 编写的终端原生 AI agent 运行时，单个约 32 MB 的二进制。后台 daemon 托管会话，会话可在重启后恢复，多终端可附加到同一会话并中途接手；支持多个命名 subagent 并行工作，可在运行中调整方向。凭据存放在 broker 中，agent 仅获得短期的、有作用域限制的 token；支持对轮数、工具调用、时间、token 和成本设置上限。通过扩展、MCP 服务器、JSON-RPC 或 daemon socket 进行构建。明确指出无沙箱，工具以用户身份运行；README 自述项目尚属早期且更新较快。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 后台 daemon 托管会话，多个终端可附加并中途接手
- 命名 subagent 并行运行，可在运行中调整
- 凭据 broker：agent 仅获得短期有范围 token
- 扩展进程隔离 + 权限清单 + 生命周期 hooks

## 适用场景

- 在终端中并行运行多个 AI agent 处理开发任务
- 通过脚本或 CI 用 `synaps chat` / `synaps send` 驱动 agent
- 使用本地模型端点离线运行 agent
- 以 JSON-RPC 将 agent 引擎嵌入其他软件

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10:  Run a crew of AI agents in your terminal, on any model, from one ~32 MB binary.
> L113: - **Agents are programs, not chat.** They happen to use language models. Run them like services.

## 星数曲线

```mermaid
xychart-beta
    title "HaseebKhalid1507/SynapsCLI 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-25", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 51 --> 65
    line [52, 56, 57, 58, 59, 60, 61, 62, 63, 64, 64]
```

2026-11-07 52 → 2026-12-07 64（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `97f3df18efcf` · [字段定义](../../DATASET.md)*
