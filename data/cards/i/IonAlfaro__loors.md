# IonAlfaro/loors

⭐ 236 · Rust · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/IonAlfaro/loors) · [官网](https://loors.dev) · 个人维护

**本地优先的 AI agent 平台：桌面工作台、CLI 与自托管面板**

以 Tauri + Rust 构建的本地优先平台，提供桌面 Studio、CLI 与自托管 Web 面板三种形态，面向需要在本地运行 agent 与可重复工作流的开发者。核心机制：Agent Mode 提供文件树、Git diff、共享浏览器、子 agent 与四级权限控制；Workflow Studio 用可视化画布编排带检查与重试上限的工作流；模型侧支持内嵌 llama.cpp 运行本地 GGUF（CUDA/Vulkan/Metal/CPU）或接入多家 API。项目处于 alpha 阶段，macOS 版本未签名需手动处理 Gatekeeper。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Agent Mode：读写并测试项目代码，含子 agent、共享浏览器与四级权限
- Workflow Studio 可视化画布，支持 Loop Guard 重试与多种触发器（cron/webhook/Telegram/email）
- 一键安装 llama.cpp 并自动检测 GPU，可浏览下载 Hugging Face GGUF 模型
- Headless CLI + 自托管面板，含 per-token 角色、JSONL 审计日志与 Prometheus 指标

## 适用场景

- 让 agent 修复失败测试并循环重试直到检查通过
- 把发票 PDF 批量转成 Excel 与汇总 PDF 的工作流
- 在 CI/CD 中按 webhook 或 cron 触发无人值守 agent 任务
- 本地推理处理不愿外发的代码与文档

## 场景标签

`工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L3:  A local-first platform for AI agents and repeatable workflows, with a desktop studio, CLI and self-hosted web panel
> L36: |**Your models**|Local GGUF models on an embedded `llama.cpp` (CUDA, Vulkan, Metal or CPU), or OpenAI, Anthropic, G
> L37: |**Headless**|`loors-cli` runs agents, one-shot CI workflows and background services triggered by cron, intervals, 

## 星数曲线

```mermaid
xychart-beta
    title "IonAlfaro/loors 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 235 --> 239
    line [238, 237, 236]
```

2026-12-16 238 → 2026-12-18 236（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `4d4510f25c51` · [字段定义](../../DATASET.md)*
