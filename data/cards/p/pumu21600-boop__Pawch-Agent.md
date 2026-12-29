# pumu21600-boop/Pawch-Agent

⭐ 15 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/pumu21600-boop/Pawch-Agent) · [官网](https://pawchagent.top) · 个人维护 · 中文 README

**Windows 本机运行的桌面 AI Agent，数据本地留存、任务闭环执行**

由 Rust（axum）服务、Svelte 前端与 Tauri 桌面壳构成的 Windows 桌面 Agent：会话、记忆、日志与用量台账落本机 SQLite，模型 Key 经 DPAPI 加密。支持 OpenAI/Anthropic/Responses/GoogleGemini 四种协议接入，工具默认 8 路并发，带会话级隔离、Worktree 分支、子代理派发、定时任务、内置可操作浏览器、2D 星图记忆库与 docx/xlsx/pptx/pdf 文档读写。提供三级审批档位、执行沙箱与检查点回退；另有无头 CLI 供脚本与 CI 集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种模型协议接入，渠道/模型/角色三层解耦配置
- 会话、记忆、台账落本机 SQLite，Key 经 DPAPI 加密
- Skill / MCP / 插件三种扩展方式，支持 OAuth 的 MCP 连接
- 三级审批档位、本地沙箱与任务级检查点回退

## 适用场景

- 在本机跑一个可操作文件、终端与浏览器的 AI Agent
- 通过 MCP 与自定义插件扩展 Agent 能力
- 用无头 CLI 在脚本或 CI 中程序化执行任务
- 按台账追踪 token 用量与费用并设全局花费上限

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L19: **Pawch Agent 是一个装在 Windows 本机的桌面级 Agent**：Rust（axum）服务 + Svelte 前端 + Tauri 桌面壳。会话、记忆、日志、用量台账全落本机；模型接你自己的渠道，Key 经 D
> L38: - 模型接入支持 OpenAI / Anthropic / Responses / **GoogleGemini** 原生协议

## 星数曲线

```mermaid
xychart-beta
    title "pumu21600-boop/Pawch-Agent 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-09", "2026-12-19", "2026-12-28", "2026-12-29"]
    y-axis "stars" 4 --> 16
    line [5, 6, 12, 14, 15, 15]
```

2026-11-30 5 → 2026-12-29 15（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0a9df531c76c` · [字段定义](../../DATASET.md)*
