# modelscope/ms-enclave

⭐ 58 · Python · Apache-2.0 · 推送 2026-11-10 · [GitHub](https://github.com/modelscope/ms-enclave) · 组织维护 · 中文 README

**为 Agent 提供基于 Docker 的安全沙箱代码执行运行时**

ms-enclave 是一个模块化的沙箱运行环境，通过 Docker 容器实现隔离执行，支持内存/CPU 限制、卷挂载、网络开关与端口映射等容器配置。提供 SandboxFactory（进程内临时沙箱）、LocalSandboxManager（本地多沙箱生命周期编排）与 HttpSandboxManager（基于内置 FastAPI 服务的远程管理）三种使用模式，并支持固定大小的沙箱池以摊薄容器启动开销。沙箱工具以 OpenAI Tools 格式的 schema 暴露给模型触发执行；支持 Python/Shell/文件操作、多语言执行器与 Jupyter 内核沙箱类型。面向需要让 LLM Agent 安全执行代码的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Docker 的隔离执行，支持内存/CPU 限制、网络开关、卷挂载与端口映射
- 沙箱工具以 OpenAI Tools 格式 schema 暴露，供模型 tool_calls 触发
- 本地/HTTP 两种管理器及自动选择机制，支持跨机分布式部署
- 沙箱池预热与 FIFO 借还机制，摊薄容器启动开销

## 适用场景

- 让 LLM Agent 在隔离环境中执行模型生成的代码
- 搭建跨机器共享的远程沙箱服务集群
- 脚本或微服务中临时安全运行一段代码
- 为多语言代码执行（python/go/java/rust 等 25 种）提供沙箱后端

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: ms-enclave is a modular and stable sandbox runtime environment that provides a secure isolated execution environmen
> L62: Expose sandbox tools to the Agent in OpenAI Tools format, allowing the model to trigger tools and execute them secu
> L18: - 🔧 Tool System: Standardized tools enabled by sandbox type (OpenAI-style schema)

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/ms-enclave 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-12-08"]
    y-axis "stars" 56 --> 59
    line [57, 58, 58]
```

2026-11-08 57 → 2026-12-08 58（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `9d6f08f26160` · [字段定义](../../DATASET.md)*
