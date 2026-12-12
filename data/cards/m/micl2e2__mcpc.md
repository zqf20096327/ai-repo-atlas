# micl2e2/mcpc

⭐ 38 · C · MIT · 推送 2026-11-30 · [GitHub](https://github.com/micl2e2/mcpc) · 个人维护

**面向 C 开发者的 MCP 协议 C23 SDK，构建原生服务器与客户端**

以现代 C（目标 C23，最低回退 C11）实现的 Model Context Protocol 库，供希望在底层基础设施与 AI 模型之间建立直接桥接的开发者使用。支持 MCP Server 端的 Tool、Resource、Prompt、Completion 与 STDIO 传输，Client 端对应功能标注为进行中；HTTP 传输为进行中。覆盖 Linux、Windows、macOS，按编译器/Glibc/系统版本给出支持矩阵，依赖 GNU Make 构建，唯一外部依赖 mjson 已内置树内。FAQ 中说明适合需要原生性能与最少运行时依赖的场景，否则建议选用 Python/JavaScript SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP Server 端支持 Tool/Resource/Prompt/Completion 与 STDIO 传输
- 目标 C23 实现，最低回退 C11，按编译器与平台给出支持矩阵
- 跨平台支持 Linux/Windows/macOS，含 MSVC/Cygwin/MinGW 路径
- 仅内置依赖 mjson（树内），无需 Python/Node.js 等运行时

## 适用场景

- 用 C 编写贴近底层基础设施的 MCP server
- 在无法安装 Python/Node.js 的环境分发 MCP 客户端或服务端
- 在多平台/多编译器环境下构建 MCP 协议实现

## 场景标签

 · 领域:AI 基础设施/MCP 协议 SDK

## 证据(README 行号)

> L5: mcpc is a M odel C ontext P rotocol library in modern C . Its major goals are:
> L293: 1. you prefer your MCP servers or clients to perform tasks in the most
> L296: 2. you wish your MCP servers or clients are distributed with minimum

## 星数曲线

```mermaid
xychart-beta
    title "micl2e2/mcpc 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-12"]
    y-axis "stars" 36 --> 39
    line [37, 38, 38]
```

2026-12-02 37 → 2026-12-12 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `9b6d57c038e2` · [字段定义](../../DATASET.md)*
