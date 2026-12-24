# CodeAlta/CodeAlta

⭐ 423 · C# · BSD-2-Clause · 推送 2026-12-23 · [GitHub](https://github.com/CodeAlta/CodeAlta) · [官网](https://codealta.io) · 组织维护

**面向开发者的本地与分布式 AI 编码代理工作区**

开源 agentic 开发环境，把 AI 编码代理、代码、终端与 Git 集中到一个工作区，支持本地、远程机器与企业级 Fleet 分发。提供桌面应用、终端 UI、CLI 与 Node/Server 组件，覆盖 Windows/macOS/Linux。会话可在机器间迁移，机器按标签调度，自建 llama.cpp 模型服务器作为 provider。多 provider 订阅或 API key 登录，声明无遥测。还含会话分叉/回退、审查工作流、自动化触发、手机端与本地统计等功能。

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

- 桌面/TUI/CLI 三形态共享 profile、provider 与会话
- Fleet：会话跨机迁移、按标签调度、机器配对与签名规则
- 内置 llama.cpp 模型服务器（CUDA/ROCm/Vulkan/Metal）与 GGUF 下载
- 声明不向开发者发送使用分析数据

## 适用场景

- 在多台机器上运行并调度 AI 编码代理会话
- 用本地 GGUF 模型为代理会话提供推理后端
- 按事件或计划自动启动代理处理 issue/PR
- 从手机跟进和操控家里的代理任务

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L5: CodeAlta is an open-source agentic development environment, local and distributed: AI coding agents, your code, term
> L53: - **Local models on your machines**: model servers install the llama.cpp build that fits each machine's GPUs (CUDA,

## 星数曲线

```mermaid
xychart-beta
    title "CodeAlta/CodeAlta 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 353 --> 429
    line [359, 361, 362, 365, 367, 376, 379, 383, 385, 389, 391, 393, 395, 401, 402, 404, 406, 411, 412, 413, 415, 419, 423]
```

2026-11-25 359 → 2026-12-24 423（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `75562fb49045` · [字段定义](../../DATASET.md)*
