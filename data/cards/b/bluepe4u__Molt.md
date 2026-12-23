# bluepe4u/Molt

⭐ 3 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/bluepe4u/Molt) · [官网](https://moltharness.dev) · 个人维护

**为前沿模型提供的极简 Rust AI harness：模型自管上下文**

用 Rust 实现的极简 agent harness：给模型一个 shell 工具、简短运行时描述、用量计表，并让模型自主编辑工作上下文（保留断言、丢弃日志等），聊天原文始终可见。命令执行默认逐条人工审查，可选 Auto 模式委托独立 reviewer 审批脚本；支持 Manual/Auto/Plan 模式、对话分叉、git worktree 并行、单文件恢复与 headless 终端用法。0.8.0 处于开发中，macOS arm64 本地测试过，CI 面向三平台，但包未经签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 模型通过单一 shell 工具自行编辑工作上下文，无内置规划或自动摘要器
- 命令执行前逐脚本人工审查，Auto 模式可委托独立 reviewer
- 原生 Rust 单可执行文件，捆绑 harness 与桌面端，无 Electron 或 Python 服务
- 支持 Ollama 本地端点、Anthropic/OpenAI/Gemini 直连 API、ChatGPT 订阅与本地网关四类路由

## 适用场景

- 在信任的代码仓库里让模型提出并执行 shell 命令，自己把控每次执行
- 希望模型自己管理上下文以降低 token 成本
- 通过 headless 示例在终端跑单个任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Molt is a minimal AI harness for frontier models, written in Rust. It gives the model **one shell tool**, a short ru
> L101: Molt owns the loop, not the window or the model provider. It sends the working conversation, a short runtime descr
> L105: |**Direct · Ollama**|Molt sends native chat messages and a single `shell` function to the local endpoint. Use a mo

## 星数曲线

```mermaid
xychart-beta
    title "bluepe4u/Molt 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `91561d0e884a` · [字段定义](../../DATASET.md)*
