# CodeAlta/CodeAlta

⭐ 412 · C# · BSD-2-Clause · 推送 2026-12-19 · [GitHub](https://github.com/CodeAlta/CodeAlta) · [官网](https://codealta.io) · 组织维护

**面向开发者的本地与分布式 AI 编码 Agent 工作区**

一个开源的 agentic development environment，把 AI 编码 agent、代码、终端和 Git 放在同一工作区，提供桌面应用、终端 UI（altatui）、命令行（altacli）以及用于多机的 Node 和 Server 组件，覆盖 Windows/macOS/Linux。Fleet 机制支持会话在多台机器间迁移、按标签调度、通过 SSH 远程安装 Node、设备签名的权限规则与审计日志；本地模型服务器按机器 GPU 安装对应 llama.cpp 构建并从 Hugging Face 下载 GGUF 模型。声明无遥测。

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

- 单脚本安装桌面/TUI/CLI 三种形态，配置与会话共享
- Fleet：会话跨机迁移、自动化按标签调度、端到端加密中继的 Server
- 本地模型服务器按 GPU（CUDA/ROCm/Vulkan/Metal）安装 llama.cpp 并管理 GGUF 模型
- 本地统计 token/成本/速度，支持项目级假名化处理敏感信息

## 适用场景

- 在一个工作区里并行管理多个 AI 编码 agent 会话
- 把编码任务调度到公司内带 GPU 或特定环境的机器上
- 用本地 GGUF 模型为 agent 会话提供私有推理后端
- 通过自动化在 issue/PR 事件或定时触发 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: CodeAlta is an open-source agentic development environment, local and distributed: AI coding agents, your code, term
> L53: - **Local models on your machines**: model servers install the llama.cpp build that fits each machine's GPUs (CUDA,
> L43: For your fleet, CodeAlta Node runs sessions and automations on an always-on machine, a build machine or a cloud VM,

## 星数曲线

```mermaid
xychart-beta
    title "CodeAlta/CodeAlta 星数(近 23 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 343 --> 418
    line [349, 351, 354, 359, 361, 362, 365, 367, 376, 379, 383, 385, 389, 391, 393, 395, 401, 402, 404, 406, 411, 412, 412]
```

2026-11-21 349 → 2026-12-20 412（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0a5c55f4d25e` · [字段定义](../../DATASET.md)*
