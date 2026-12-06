# TaewoooPark/Motifcode

⭐ 82 · TypeScript · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/TaewoooPark/Motifcode) · 个人维护

**为 Motif-3 模型定制的终端编码 agent 客户端**

以 Claude Code 的交互形态为参照构建的终端编码 agent：上方 transcript、下方带边框提示符、`/` 命令、`@` 提及、权限确认与 `.motif/` 目录，其工具集、提示布局、解析器与失败处理针对 Motif-3（256K context）逐项实测调校。通过 OpenRouter、Infron 或 Morphfactory 接入 API key；支持 MCP 服务器（stdio/HTTP/SSE）、八个内置预设、skills 安装与从 Codex/Claude 导入配置。需 Node 20.3+，单文件包、无运行时依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 针对 Motif-3 定制的工具集、提示布局与 tool-call 解析器
- MCP 支持：stdio/Streamable HTTP/SSE，八个内置预设（context7、github、playwright 等）
- skills/插件安装，可从 Codex 与 Claude 客户端导入 MCP 配置
- 交互、单任务（-p）与脚本管道三种运行模式

## 适用场景

- 在终端用 Motif-3 进行编码任务
- 为 Motif-3 注册并管理 MCP 服务器与 OAuth 登录
- 复用已有 Codex/Claude 的 MCP 配置接入本工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  A coding agent harness built for one model: Motif-3.
> L31: Motifcode is a terminal coding agent in the shape of Claude Code — a transcript
> L93: Needs **Node 20.3+**. The package is one file with no runtime dependencies.

## 星数曲线

```mermaid
xychart-beta
    title "TaewoooPark/Motifcode 星数(近 9 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-12", "2026-11-15", "2026-11-18", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 76 --> 83
    line [77, 79, 78, 77, 78, 80, 81, 82, 82]
```

2026-11-06 77 → 2026-12-06 82（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `85c00d4eba05` · [字段定义](../../DATASET.md)*
