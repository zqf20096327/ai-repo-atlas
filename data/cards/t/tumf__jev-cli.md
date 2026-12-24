# tumf/jev-cli

⭐ 23 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/tumf/jev-cli) · [官网](https://docs.typesafe.ai/introduction) · 个人维护

**调用 TypeSafe Jev API 的无依赖 CLI，输出类型化判定结果**

jev-cli 是一个零依赖的 Python CLI 与 stdio MCP 服务器，向 TypeSafe Jev 服务发送文本/JSON/文件/图片状态，返回三类类型化判定：noul（yes/no 概率）、choice（选项选择）、score（有序量表打分），支持单值输出便于 shell 脚本与批量 run 请求。默认接入 TypeSafe 官方 API，可切换 Vercel AI Gateway、OpenRouter、Cloudflare Clef 与自定义代理；需 uv 与对应 provider 的 API key。附带可安装到项目或 Claude 技能目录的 Agent Skill。项目自述为非官方社区项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种类型化判定原语：noul/choice/score，默认输出紧凑 JSON
- 同一安装附带 stdio MCP 服务器 jev-mcp，向 MCP 宿主暴露四个工具
- 支持官方 API、Vercel AI Gateway、OpenRouter、Cloudflare Clef、自定义代理五种 provider
- 支持图片输入（PNG/JPEG，结构校验）与 stdin/文件/JSON 状态输入

## 适用场景

- 在 shell 脚本或管道中对文本做紧急性/意图等二分类判定
- 通过 MCP 让 agent 宿主调用类型化判定工具
- 批量对同一状态发送多个独立问题以减少 API 调用

## 场景标签

 · 领域:LLM 工具/命令行客户端

## 证据(README 行号)

> L5: A small CLI and stdio MCP server for TypeSafe Jev. Send text or JSON state, ask typed questions, and receive machine
> L7: The `jev` command is useful when application code needs a fast classification or judgment instead of generated prose
> L25: - Supports all three Jev primitives: `noul`, `choice`, and `score`

## 星数曲线

```mermaid
xychart-beta
    title "tumf/jev-cli 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-25 23 → 2026-12-24 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f8ac3e48e06f` · [字段定义](../../DATASET.md)*
