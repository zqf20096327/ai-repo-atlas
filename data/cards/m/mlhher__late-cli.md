# mlhher/late-cli

⭐ 458 · Go · NOASSERTION · 推送 2026-12-01 · [GitHub](https://github.com/mlhher/late-cli) · 个人维护 · 中文 README

**面向编程任务的开发者 CLI agent：以子代理隔离保护主上下文**

用 Go 编写的命令行编码 agent。机制上：主编排器不含文件写入工具、以 AST 拦截会改动仓库的 bash 重定向，编辑强制放入一次性并行子代理执行，结束后仅返回结构化诊断；支持混合模型路由（/model 切换）与并行子代理数量配置。单静态二进制、无运行时依赖，可连接本地 llama-server 或通过 OPENAI_* 环境变量接入云 API；支持 rootless Podman 无人值守运行、MCP 与插件。限制：无人值守模式文档标注为不受支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 主编排器物理移除写入工具并 AST 拦截 bash 改写，编辑走一次性并行子代理
- 单静态 Go 二进制，零依赖，自动连接 :9931 的 llama-server
- /model 混合路由：编排器与工人可分别指定本地或云模型
- late-podman 支持 rootless 容器内无人值守运行与 MCP/插件系统

## 适用场景

- 在本地小模型上运行长时程重构与多文件任务
- 夜间无人值守批量执行大规模改动
- 用便宜模型跑工人、强模型做编排以降低成本

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9:  Late strips write tools from the planner and blocks bash workarounds.
> L62: 1. **Hard-Enforced Tool Pruning (Not a Prompt Suggestion):** The Orchestrator literally has no file-writing tools a
> L64: 3. **Parallel Subagents:** Independent plan steps run concurrently across isolated workers (`--max-async-subagents`
> L102: Start `llama-server` on port `:9931` with any GGUF and launch `late`.

## 星数曲线

```mermaid
xychart-beta
    title "mlhher/late-cli 星数(近 11 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-02"]
    y-axis "stars" 445 --> 460
    line [452, 453, 454, 446, 455, 456, 457, 458, 459, 458, 458]
```

2026-10-30 452 → 2026-12-02 458（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `1876c8ce67b8` · [字段定义](../../DATASET.md)*
