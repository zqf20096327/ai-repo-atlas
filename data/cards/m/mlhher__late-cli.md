# mlhher/late-cli

⭐ 468 · Go · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/mlhher/late-cli) · 个人维护 · 中文 README

**本地/云端模型的 CLI 编码 agent 编排器：主上下文仅 54k 完成超长任务**

Go 编写的单二进制编码 agent：将文件写入工具从主编排器剥离并 AST 拦截 bash 改写，强制所有编辑在一次性并行子代理中执行，子代理结束后仅返回结构化诊断，保持编排器上下文稳定。支持经 llama-server 零配置连接本地 GGUF 模型，或通过 OPENAI_BASE_URL 等环境变量接入云 API，TUI 内 /model 可切换混合路由。提供 late-podman 无根容器通宵自治运行、插件系统、MCP 与 Git worktrees 支持。README 含第三方评语与自称自研过程中使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 主编排器物理移除写工具、bash 重定向 AST 拦截，编辑强制走并行子代理
- 支持本地 llama-server 零配置连接与云 API 混合模型路由（/model）
- late-podman 无根容器通宵自治与 --yolo 免审批模式
- 内嵌离线 cl100k 分词器、MCP/Agent Skills 与插件系统

## 适用场景

- 让本地量化小模型完成超单上下文长度的大型重构任务
- 在无根容器中通宵无人值守跑大规模代码修改
- 用小型编排模型搭配廉价/本地 worker 混合路由降低 token 开销

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L62: 1. **Hard-Enforced Tool Pruning (Not a Prompt Suggestion):** The Orchestrator literally has no file-writing tools a
> L64: 3. **Parallel Subagents:** Independent plan steps run concurrently across isolated workers (`--max-async-subagents`
> L99: Late is model-agnostic—run 100% locally, in the cloud, or split orchestrator and worker models on the fly.

## 星数曲线

```mermaid
xychart-beta
    title "mlhher/late-cli 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-28", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 457 --> 469
    line [458, 459, 458, 460, 461, 462, 463, 464, 465, 467, 468, 468]
```

2026-11-24 458 → 2026-12-23 468（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `49793c39d4ad` · [字段定义](../../DATASET.md)*
