# Jozkah/flint

⭐ 22 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Jozkah/flint) · 个人维护

**本地优先的桌面 AI 工作区：本地模型对话与沙箱 Agent 协作**

基于 Tauri 的桌面应用，Jan 的独立分支，数据可迁移。提供聊天（项目分组、分屏）、Cowork 文件任务（沙箱内读写与命令执行、逐项审批、Git worktree、diff 审查与检查点）、多模型讨论室与并行子 Agent。模型侧支持从 Hugging Face 下载 GGUF（Apple silicon 上 MLX）、导入本地 GGUF、接入 OpenAI/Anthropic 兼容云端 provider，密钥存于系统钥匙串。沙箱依赖各 OS 原生机制（bubblewrap/Seatbelt/AppContainer）。安装包未签名；macOS 本地模型需 Apple silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 沙箱 Cowork Agent：读写与命令需审批，diff 审查、检查点与回滚
- 多 provider 模型管理：GGUF/MLX 本地模型 + OpenAI/Anthropic 兼容云端
- 可选 CUDA 引擎附加包，默认 Vulkan 回退，含校验与离线安装
- CLI 支持无头运行、JSON-lines API 与后台任务

## 适用场景

- 让 Agent 在受控沙箱内修改本地项目文件并逐项审批
- 在无遥测的本地环境与模型对话处理文档
- 多个模型就同一议题进行带主持人的讨论并生成综合结论

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L3: **A local-first AI workspace for your desktop.** Chat with models on your own computer, let an agent work on your fi
> L19: - **Cowork** for tasks that touch files. An agent reads, writes and runs commands in a sandbox, in the folder you a
> L31: - **Your models:** browse and download GGUF models directly from Hugging Face in **Discover**, use MLX repositories

## 星数曲线

```mermaid
xychart-beta
    title "Jozkah/flint 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 23
    line [10, 11, 19, 21, 22, 22]
```

2026-12-02 10 → 2027-01-01 22（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3a5b6f48b678` · [字段定义](../../DATASET.md)*
