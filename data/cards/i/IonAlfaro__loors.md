# IonAlfaro/loors

⭐ 237 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/IonAlfaro/loors) · [官网](https://loors.dev) · 个人维护

**本地优先的 AI agent 与可复用工作流平台（桌面端+CLI+自托管面板）**

Loors 提供 Agent Mode 与 Workflow Studio 两种核心模式：前者读取、编辑并测试项目，带实时 diff、共享浏览器、子代理、后台命令与四级权限控制，完成后运行项目自身测试并可回退未通过的改动；后者以可视化方式编排带检查与重试上限的工作流，可由自然语言描述生成。模型侧支持内嵌 llama.cpp 运行本地 GGUF（CUDA/Vulkan/Metal/CPU），或接入多家云端与兼容端点。同一引擎可通过 CLI、cron、webhook、Telegram、email 触发，并支持 HTTP API 与 Docker 部署。Alpha 阶段，安装为免 root 脚本或安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Agent Mode：读取/编辑/测试项目，四级权限与沙箱执行
- Workflow Studio：可视化工作流，测试通过前自动重试
- 内嵌 llama.cpp 运行本地 GGUF（CUDA/Vulkan/Metal/CPU）
- Headless：CLI、cron、webhook、Telegram/email 触发，HTTP API

## 适用场景

- 让 agent 修复失败测试并在本地验证结果
- 把可复用工作流接入 CI/CD 或服务器定时触发
- 本地模型推理，数据不出机器

## 场景标签

`工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L2:  Local-first AI agents and repeatable workflows.
> L19: - **Your models.** GGUF models on an embedded `llama.cpp` (CUDA, Vulkan, Metal or CPU), or OpenAI, Anthropic, Gemin

## 星数曲线

```mermaid
xychart-beta
    title "IonAlfaro/loors 星数(近 12 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 233 --> 242
    line [238, 237, 236, 235, 234, 240, 241, 239, 237, 238, 237, 237]
```

2026-12-16 238 → 2027-01-02 237（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `083c9cc43946` · [字段定义](../../DATASET.md)*
