# TaewoooPark/Motifcode

⭐ 81 · TypeScript · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/TaewoooPark/Motifcode) · 个人维护 · 中文 README

**为 Motif-3 模型定制的终端编码 Agent（类 Claude Code 形态）**

Motifcode 是一个终端编码 Agent 宿主（harness），交互形态对标 Claude Code：上方对话记录、下方带边框提示符、`/` 命令、`@` 提及、权限确认与 `.motif/` 配置目录，但其工具集、提示布局、解析器与故障处理均针对 Motif-3（314B-A13B、256K 上下文）实测调整。新装默认通过 OpenRouter 接入，可选 Infron 或 Morphfactory（BETA），首跑保存 API key 到 `~/.motif/.env`。需 Node 20.3+，单文件无运行时依赖。内置 8 个 MCP 预设、技能安装与 OAuth 登录管理，支持从 Codex/Claude 导入 MCP 配置。README 声明这是独立开源项目，非 Motif 官方。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 针对 Motif-3 定制的工具调用解析、提示布局与故障恢复
- 内置 8 个 MCP 预设（context7/github/playwright/filesystem 等）
- 支持从 Codex/Claude 导入 MCP 配置，技能可从本地/Git/marketplace 安装
- motif doctor 检测端点的鉴权、tool-call 与推理解析器、前缀缓存

## 适用场景

- 用 Motif-3 在终端执行编码任务（会话或单任务模式）
- 为本地/远程 MCP 服务器做注册、鉴权与连接检查
- 从其他客户端迁移已有的 MCP 服务器配置

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L31: Motifcode is a terminal coding agent in the shape of Claude Code — a transcript
> L93: Needs **Node 20.3+**. The package is one file with no runtime dependencies.
> L100: The first session offers **OpenRouter** (default), **Infron**, and **Morphfactory (BETA)**. It asks for

## 星数曲线

```mermaid
xychart-beta
    title "TaewoooPark/Motifcode 星数(近 9 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-15", "2026-11-18", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 76 --> 82
    line [79, 77, 79, 78, 77, 78, 80, 81, 81]
```

2026-11-01 79 → 2026-12-04 81（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `fc55db7baa7e` · [字段定义](../../DATASET.md)*
