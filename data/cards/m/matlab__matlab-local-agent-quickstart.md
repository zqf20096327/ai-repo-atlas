# matlab/matlab-local-agent-quickstart

⭐ 13 · MATLAB · BSD-3-Clause · 推送 2026-12-14 · [GitHub](https://github.com/matlab/matlab-local-agent-quickstart) · [官网](https://mathworks.com/matlabcentral/discussions/ai) · 组织维护

**让本地 LLM 编码代理在离线状态下操作 MATLAB 的快速上手指南**

该仓库将本地 LLM 运行时、OpenCode 编码代理与 MATLAB MCP Server 三者连接，针对本地模型调整配置，并以五个演示验证整套流程。提供 MATLAB 就绪检查脚本，检测内存、GPU、MATLAB 版本等并划分 Small/Medium 两档硬件层级，输出推荐模型、量化方式与上下文窗口；setup/configs 提供各组件配置模板，verifySetup 逐项验证运行端点、模型加载与上下文预算。要求 MATLAB R2025a+、Git、Node.js，演示均不依赖额外工具箱。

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

- checkLocalAI 就绪检查：自动分层并推荐模型/量化/上下文窗口
- 支持 Ollama、LM Studio、llama.cpp 三种本地运行时
- verifySetup 验证运行端点、模型加载与上下文预算
- 五个带验证脚本的演示（修复错误、代码现代化、补测试、提速、传感数据分析）

## 适用场景

- 在不外发代码和提示词的前提下让 AI 代理修改 MATLAB 代码
- 为本地模型配置合适的上下文窗口并验证部署
- 用本地 LLM 为遗留 MATLAB 工具函数补测试套件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: This repository connects three pieces: a local LLM runtime, the
> L15: - One local LLM runtime: Ollama, LM Studio, or llama.cpp

## 星数曲线

```mermaid
xychart-beta
    title "matlab/matlab-local-agent-quickstart 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-11-08", "2026-11-11", "2026-12-09", "2026-12-16", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 5 --> 14
    line [6, 7, 8, 10, 11, 12, 13, 13]
```

2026-10-29 6 → 2026-12-26 13（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `8d8c44f46010` · [字段定义](../../DATASET.md)*
