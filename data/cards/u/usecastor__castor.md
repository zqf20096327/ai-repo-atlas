# usecastor/castor

⭐ 19 · Rust · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/usecastor/castor) · [官网](https://usecastor.dev) · 个人维护

**给云编码 Agent 提供本地沙箱执行的 Rust MCP 基础设施**

Castor 以 in-process Rust MCP 服务器形式运行，让云端编码模型只负责规划与评审，仓库内的实际工作（读写、编辑、搜索、跑命令与测试）交给本地一个 10 工具沙箱 coworker 执行。通过 3 个 MCP 工具（任务分发、后台任务管理、引擎生命周期）对接任意 OpenAI 兼容引擎，利用命名会话与 KV 缓存保持 prefix cache 热态以降低 token 消耗。写操作经 AST 语法门校验，沙箱按 OS 分别用 Landlock+seccomp、restricted tokens、Seatbelt 实现。CLI 提供无头运行、trace 查看器与遥测统计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3 个 MCP 工具对接云模型与本地 10 工具沙箱 agent
- 任意 OpenAI 兼容引擎可用（llama.cpp、vLLM、Ollama、LM Studio 等）
- 命名会话复用保持 prefix cache 热态（98.1% 缓存命中率）
- 按 OS 原生隔离：Landlock+seccomp / restricted tokens / Seatbelt

## 适用场景

- 让 Claude Code 等 MCP 客户端把仓库工作下沉到本地执行
- 内网/离线环境下运行编码 agent 并控制云 token 开销
- 给本地模型跑带沙箱隔离的代码修改与测试任务
- 用 trace viewer 与 stats 卡片审计 agent 的执行过程与成本

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: **Local execution for cloud coding agents.** Cloud models plan and review; Castor runs repo work locally through a 
> L65: Cloud model (plan / review)  <->  3 MCP tools  <->  Local 10-tool sandboxed coworker  <->  OpenAI-compatible engine
> L91: Writes from `write_file` and `edit_file` pass an AST syntax gate before they reach disk. Sessions are persistent an

## 星数曲线

```mermaid
xychart-beta
    title "usecastor/castor 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-07", "2026-12-21", "2026-12-25", "2026-12-26"]
    y-axis "stars" 13 --> 20
    line [14, 15, 16, 17, 19, 19]
```

2026-11-27 14 → 2026-12-26 19（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c7ec56a52e62` · [字段定义](../../DATASET.md)*
