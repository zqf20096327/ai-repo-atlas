# jaddd14/gitcode-agent

⭐ 13 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/jaddd14/gitcode-agent) · 个人维护

**本地优先的终端编码 agent，用 Rust 编写**

GitCode 是用 Rust 编写的终端编码 agent，在现有仓库中工作：读取与搜索文件、编辑文本与 notebook、应用补丁、按权限控制运行 shell 命令。支持 Anthropic Messages、OpenAI Chat Completions/Responses 及兼容端点，可交互切换 provider；会话保存在本地并支持 /resume 与从 Claude Code、Codex 导入日志；接近上下文上限时自动摘要压缩。改文件、执行命令、联网工具均需用户批准。5.1.0 版仅提供 Linux 与 Windows 构建，无 macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Anthropic/OpenAI 等多协议端点与 API-key/Bearer 认证，凭据存于本地
- 权限控制：编辑、shell、网络、MCP 调用默认需批准，plan 模式只读
- 本地会话保存、/resume 恢复与自动上下文压缩（/compact）
- 支持 MCP 工具调用、hooks、可配置 agents 与 skills

## 适用场景

- 在终端里让模型调查并修改现有代码仓库
- 通过权限审批与 diff 审查控制 agent 的代码改动
- 导入并继续 Claude Code/Codex 的历史会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L22: GitCode is a local-first terminal coding agent written in Rust. It works with an existing repository, uses a config
> L29: - Supports Anthropic Messages, OpenAI Chat Completions, OpenAI Responses, and compatible endpoints. Use `/provider`

## 星数曲线

```mermaid
xychart-beta
    title "jaddd14/gitcode-agent 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-16", "2026-12-19", "2026-12-29"]
    y-axis "stars" 8 --> 14
    line [9, 10, 11, 12, 13, 13]
```

2026-11-30 9 → 2026-12-29 13（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `bad48073fbad` · [字段定义](../../DATASET.md)*
