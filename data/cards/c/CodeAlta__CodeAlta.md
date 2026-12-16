# CodeAlta/CodeAlta

⭐ 406 · C# · BSD-2-Clause · 推送 2026-12-16 · [GitHub](https://github.com/CodeAlta/CodeAlta) · [官网](https://codealta.io) · 组织维护

**本地与分布式的 AI 编码 agent 开发工作区**

开源 agentic development environment，将 AI 编码 agent、代码、终端与 Git 集中于一个工作区，支持从单机到跨组织的分布式运行。提供桌面应用、终端 UI、命令行三种形态，另有 Node（常驻机器跑会话/自动化）与 Server（团队汇聚）。可中途迁移会话到其他机器，通过 llama.cpp 模型服务器按 GPU 构建（CUDA/ROCm/Vulkan/Metal）本地运行 GGUF 模型；支持多 provider 登录、自动化调度、评审与本地统计。无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面/TUI/CLI 三种形态共享 profile、provider 与会话
- Fleet：会话跨机器迁移、按标签调度自动化、设备签名规则与审计日志
- 本地模型服务器按机器 GPU 安装 llama.cpp 构建，从 Hugging Face 下载 GGUF
- 本地语音输入与语义搜索模型在本机运行，声明无遥测

## 适用场景

- 在一台笔记本上管理本机与其他机器上的编码 agent 会话
- 团队通过 Server 汇聚人员与机器，按预算和标签分配任务
- 在带 GPU 的构建机上用本地模型跑会话

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L5: CodeAlta is an open-source agentic development environment, local and distributed: AI coding agents, your code, term
> L53: - **Local models on your machines**: model servers install the llama.cpp build that fits each machine's GPUs (CUDA,

## 星数曲线

```mermaid
xychart-beta
    title "CodeAlta/CodeAlta 星数(近 23 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 334 --> 410
    line [340, 344, 347, 349, 351, 354, 359, 361, 362, 365, 367, 376, 379, 383, 385, 389, 391, 393, 395, 401, 402, 404, 404]
```

2026-11-17 340 → 2026-12-16 404（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `8f9760034551` · [字段定义](../../DATASET.md)*
