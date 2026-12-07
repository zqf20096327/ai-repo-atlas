# CodeAlta/CodeAlta

⭐ 389 · C# · BSD-2-Clause · 推送 2026-12-06 · [GitHub](https://github.com/CodeAlta/CodeAlta) · [官网](https://codealta.io) · 组织维护

**为开发者在统一工作区运行与管理多个 AI 编码 agent 的环境**

开源的 agentic 开发环境，把 AI 编码 agent、代码、终端与 Git 集中在一个工作区，支持本机或跨机器分布式运行，覆盖 Windows/macOS/Linux，提供 Desktop、TUI、CLI、Node 与 Server 多种形态。核心机制包括会话分叉与回滚、worktree 隔离、跨机器会话迁移、`alta llama` 管理本地模型服务器（按 GPU 架构安装 llama.cpp 构建）、设备签名的权限规则与端到端加密中继；声明无遥测数据上报。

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

- Desktop/TUI/CLI/Node/Server 多形态，一套 profile 与会话共享
- 跨机器会话迁移与自动化调度，按标签选择机器
- 本地模型服务器：按 CUDA/ROCm/Vulkan/Metal 安装 llama.cpp，从 Hugging Face 下载 GGUF 模型
- 声明不发送使用分析遥测

## 适用场景

- 在一个界面里并行管理多个 AI 编码 agent 会话
- 在团队多台机器上分发和迁移 agent 任务
- 用本地 GPU 机器运行 llama.cpp 模型作为会话后端

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L5: CodeAlta is an open-source agentic development environment, local and distributed: AI coding agents, your code, term
> L53: - **Local models on your machines**: model servers install the llama.cpp build that fits each machine's GPUs (CUDA,
> L66: - **Sessions & delegation**: run agents in split panes; resume, queue, steer and delegate work; archive finished se

## 星数曲线

```mermaid
xychart-beta
    title "CodeAlta/CodeAlta 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 277 --> 399
    line [287, 330, 331, 334, 336, 337, 338, 340, 344, 347, 349, 351, 354, 359, 361, 362, 365, 367, 376, 379, 383, 385, 389, 389]
```

2026-11-07 287 → 2026-12-07 389（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `977898a93fe8` · [字段定义](../../DATASET.md)*
