# matlab/matlab-local-agent-quickstart

⭐ 13 · MATLAB · BSD-3-Clause · 推送 2026-12-14 · [GitHub](https://github.com/matlab/matlab-local-agent-quickstart) · [官网](https://mathworks.com/matlabcentral/discussions/ai) · 组织维护

**在本地运行 AI 编码代理操作 MATLAB 的快速起步指南**

该仓库将本地 LLM 运行时（Ollama/LM Studio/llama.cpp）、OpenCode 编码代理与 MATLAB MCP Server 三者组合，提供面向本地模型的调优配置，并通过就绪检查脚本 checkLocalAI 检测内存、GPU、软件版本，划分硬件档位并给出推荐模型、量化格式与上下文窗口。附五个演示（修错、代码现代化、补测试、提速、传感数据分析）覆盖真实 MATLAB 任务，全部依赖均可留在本机运行，模型与提示不发送到云端。要求 MATLAB R2025a 及以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 组合本地 LLM 运行时 + OpenCode 代理 + MATLAB MCP Server 三件套
- checkLocalAI 检测硬件与软件并分档推荐模型、量化与上下文窗口
- 五个含验证脚本的演示任务，均在基础 MATLAB 上运行
- 强调本地上下文窗口设置以避免代理静默遗忘

## 适用场景

- 在本机搭建不外发代码的 MATLAB AI 编码助手
- 让代理修复、测试、优化既有 MATLAB 代码库
- 按硬件档位选择合适的本地模型与运行时

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: This repository connects three pieces with settings tuned for local models: a
> L6: local LLM runtime, the OpenCode coding agent, and the
> L7: MATLAB MCP Server. Five demos

## 星数曲线

```mermaid
xychart-beta
    title "matlab/matlab-local-agent-quickstart 星数(近 8 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-12-09", "2026-12-16", "2026-12-23", "2026-12-25", "2027-01-01"]
    y-axis "stars" 5 --> 14
    line [6, 7, 8, 10, 11, 12, 13, 13]
```

2026-11-06 6 → 2027-01-01 13（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6e4fe25dce73` · [字段定义](../../DATASET.md)*
