# mttydev/miao

⭐ 508 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/mttydev/miao) · [官网](https://mtty.dev/miao) · 个人维护 · 中文 README

**终端里的开源 AI 编码代理，自带会话与成本可见**

以 Rust/TypeScript 实现的终端 AI 代理，支持多提供商接入、会话内切换模型、子代理任务委派、文件编辑与 shell 执行、可选 LSP 诊断与 MCP 集成。核心机制围绕模型外围工程：durable 会话历史（列出/重开/分叉/导出）、Context Epochs 缓存前缀保持、逐轮用量与成本遥测、带预算上限的可选自主循环。当前 pre-1.0，V1 运行时已移除。macOS/Linux 用 bash 脚本安装，Windows 用 PowerShell 脚本，二进制未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多提供商接口，会话内切换模型，可按代理配置专属模型与权限
- durable 会话：可列出、重开、分叉、导出，事件化历史
- 逐轮用量、估算成本、首 token 时间与 prompt-cache 遥测
- 可配置预算（成本/token/轮次/时长）约束的自主循环

## 适用场景

- 在终端里让代理理解陌生仓库并修复失败的测试
- 长时间任务中途补充约束而不打断当前执行
- 按成本与 token 预算控制代理的自主运行
- 对比不同模型在同一工作流下的表现

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: **miao is an open-source AI agent that works with you in the terminal.** Use the models you choose to write code, r
> L37: Use multiple providers in one interface, switch models within a session, and configure specialist agents with their

## 星数曲线

```mermaid
xychart-beta
    title "mttydev/miao 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 0 --> 544
    line [22, 86, 98, 128, 137, 180, 232, 275, 333, 393, 414, 458, 487, 497]
```

2026-11-26 22 → 2026-12-12 497（+475）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f746169c4ae7` · [字段定义](../../DATASET.md)*
