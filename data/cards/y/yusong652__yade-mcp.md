# yusong652/yade-mcp

⭐ 27 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/yusong652/yade-mcp) · [官网](https://pypi.org/project/yade-mcp/) · 个人维护 · 中文 README

**让 AI agent 通过对话运行 YADE 离散元仿真的 MCP 服务器**

一个 MCP 服务器，将 AI agent 接入 YADE 离散元方法引擎：提供 7 个工具，其中 2 个文档工具可在 YADE 未运行时浏览和 BM25 检索其 Python API、手册与示例脚本，5 个执行工具通过运行在 YADE 进程内的 bridge 包执行代码、提交后台长任务、查看状态与中断。支持多客户端（Claude Code、Codex CLI 等），agent 与 YADE 分进程运行且共享同一会话。需预装 YADE 与 uv，bridge 需装入 YADE 内嵌解释器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个 MCP 工具：文档树浏览、BM25 检索、实时代码执行、后台任务管理
- agent 与 YADE 分离进程运行，多 agent 可访问同一仿真会话
- 长仿真以后台任务运行，可在迭代边界停止并续跑
- 文档工具无需 YADE 运行即可检索

## 适用场景

- 用自然语言对话驱动 DEM 颗粒仿真
- 让 agent 边跑仿真边读取中间结果并调整参数
- 为岩土力学科研查询 YADE API 与手册后生成脚本

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L16: **yade-mcp** connects AI agents to YADE, the open-source discrete element method engine, through the Model Context 
> L29: ## Tools (7)
> L31: Two documentation tools, which work without YADE running, and five execution tools, which require the bridge, a sma

## 星数曲线

```mermaid
xychart-beta
    title "yusong652/yade-mcp 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-07", "2026-12-20"]
    y-axis "stars" 14 --> 28
    line [15, 16, 23, 24, 27, 27]
```

2026-11-21 15 → 2026-12-20 27（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4f3beadeb25c` · [字段定义](../../DATASET.md)*
