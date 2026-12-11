# pooriayousefi/sauron

⭐ 4 · C++ · 推送 2026-11-20 · [GitHub](https://github.com/pooriayousefi/sauron) · 个人维护

**连接 OpenAI 兼容模型与 MCP 工具服务器的 C++20 单智能体运行时**

SAURON 是一个 C++20 编写的单智能体运行时：启动时选择一个 persona（系统提示）和一个 OpenAI 兼容模型，自动连接已配置的 MCP 工具服务器并发现工具，将工具暴露给模型、分派工具调用并把结果回传，循环直到模型给出最终回答或达到次数上限。支持 stdio 与 Streamable HTTP 两种传输方式，内置 9 个可运行的 MCP 工具服务器与 9 个 persona 配置。LLM 服务须由用户自行运行，SAURON 不启动或管理推理服务器。无 CMake/Make 构建系统，需从源码用 clang++/g++ 编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 启动时自动发现 MCP 工具并按提供方服务器路由工具调用
- 支持 stdio 与 Streamable HTTP 两种 MCP 传输方式
- 内置 9 个 MCP 工具服务器与 9 个 persona 系统提示
- 配置文件驱动：provider、MCP 服务器、系统提示均为 JSON

## 适用场景

- 让本地或托管的 OpenAI 兼容模型调用自建 MCP 工具
- 用不同 persona（安全分析、代码评审、测试设计等）执行对应任务
- 在 C++ 项目中集成 MCP 客户端与 OpenAI 工具桥接

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: SAURON is a C++20, single-agent runtime that connects an OpenAI-compatible
> L10: SAURON discovers the enabled tools, makes them available to the model, dispatches
> L26: start or manage it. When a tool call is made, SAURON dispatches it to the MCP

## 星数曲线

```mermaid
xychart-beta
    title "pooriayousefi/sauron 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-11"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-11-30 4 → 2026-12-11 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `8b427f3d8a03` · [字段定义](../../DATASET.md)*
