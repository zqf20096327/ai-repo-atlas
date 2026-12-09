# danilokhury/Synabun

⭐ 78 · JavaScript · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/danilokhury/Synabun) · [官网](https://synabun.ai) · 个人维护

**本地持久记忆 MCP 服务器，为 AI 编码工具保存跨会话上下文**

自托管的持久记忆 MCP 服务器与本地 AI 工作区：把 AI 编码工具在会话中学到的内容存入单个 SQLite 文件，通过 remember/recall/reflect/forget 等 MCP 工具供 Claude Code、Codex、OpenCode、Gemini CLI 及任意 MCP 客户端读写。附带 Neural Interface 本地 Web 应用，提供 3D 记忆地图、终端/文件管理器面板、Assistant 任务分派、自动化调度、浏览器工具与备份恢复。运行需 Node.js 22.19+，模型访问由用户自己的工具账号提供，接口无登录且不建议暴露端口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久记忆存于本地单个 SQLite 文件，无需账号、云服务或 API key
- MCP 服务器接入 Claude Code/Codex/Gemini CLI/OpenCode，一键开关或复制配置接入 Cursor/Windsurf
- 关键词与语义混合搜索，recall 支持 token 预算的紧凑结果
- Assistant 规划任务并分派给编码代理，可从 WhatsApp 发消息

## 适用场景

- 让 AI 编码工具在下一个会话记住部署分支等约定，不再重复说明
- 在 3D 地图上浏览、编辑、删除代理记住的内容
- 把任务模板保存为循环或定时自动化

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: **SynaBun is an open-source, self-hosted AI workspace and persistent memory MCP server: SynaBun Assistant coordinat
> L22: `synabun` starts the app. `synabun mcp` is the MCP server on stdio, for any MCP client:

## 星数曲线

```mermaid
xychart-beta
    title "danilokhury/Synabun 星数(近 7 点)"
    x-axis ["2026-11-10", "2026-11-12", "2026-11-13", "2026-11-28", "2026-12-05", "2026-12-07", "2026-12-09"]
    y-axis "stars" 69 --> 79
    line [70, 73, 75, 76, 77, 78, 78]
```

2026-11-10 70 → 2026-12-09 78（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `fc6d3c3687d6` · [字段定义](../../DATASET.md)*
