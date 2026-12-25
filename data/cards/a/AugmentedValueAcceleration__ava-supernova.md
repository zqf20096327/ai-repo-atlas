# AugmentedValueAcceleration/ava-supernova

⭐ 12 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/AugmentedValueAcceleration/ava-supernova) · [官网](https://avasupernova.com) · 组织维护

**开源 AI 编码 agent（VS Code 扩展），BYOK 或本地模型，带持久记忆**

Ava Supernova 是一个开源 AI 编码 agent，以 VS Code 扩展为主要形态，另有 CLI（本仓库运行）与计划中的桌面 IDE。它读取代码库、与用户协商计划、逐任务执行，并将记忆、任务、历史以明文文件保存在本地 ~/.ava。按 BYOK 模式运行：用户填入各提供商 API key 或连接本地模型服务，无账号与订阅、无遥测。内置 6 种模式（Code/Plan/Chat/Teach/Security/Write）、多角色 persona 编排、多模型 fleet 路由，以及一个校验完成声明的诚实门控。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 种模式（Code/Plan/Chat/Teach/Security/Write）与前缀切换
- 本地文件记忆（~/.ava/memory）与可编辑的 Memory 页面
- 自建或内置三种多模型 fleet，按任务路由到不同模型
- 诚实门控：核对工具调用证据后才允许 'done' 声明

## 适用场景

- 在不订阅云端编码助手的条件下在 VS Code 里做 agent 式编码
- 用本地模型跑一个不联网上传数据的编码助手
- 让 agent 按批准过的任务树逐项实现功能

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L28: Agentic coding shouldn't be a luxury. Ava Supernova is a full AI coding agent — she reads your codebase, plans the 
> L32: - **No account, no sign-in, no subscription.** Install, add an API key from any supported provider (or point her at
> L130: |**Local**|Ollama, LM Studio, vLLM, llama.cpp, Jan or any standard API-format endpoint — found on your computer au

## 星数曲线

```mermaid
xychart-beta
    title "AugmentedValueAcceleration/ava-supernova 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-23 12 → 2026-12-25 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ced233ce06ca` · [字段定义](../../DATASET.md)*
