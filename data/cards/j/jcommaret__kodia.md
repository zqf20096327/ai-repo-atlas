# jcommaret/kodia

⭐ 41 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/jcommaret/kodia) · 个人维护

**基于 VS Code 的开源 AI 代码编辑器，可接入云端或本地模型**

从 Void 分叉而来、构建于 VS Code 之上的 AI 代码编辑器，提供聊天侧栏（普通/检索/Agent 三模式）、Apply 与 Ctrl+K 行内编辑（diff 确认）、检查点回退、FIM 补全、长时会话 Agent 窗口。用户自带模型：通过 API key 接入云服务商，或连接本机运行的模型，不经过 Kodia 服务器。支持 MCP 工具、附件、提交信息生成，兼容 .cursorrules/AGENTS.md 等既有规则文件，可从 VS Code/Cursor/Windsurf 导入设置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聊天侧栏三模式：Normal/Gather/Agent，Agent 修改文件需批准
- 云端与本地模型均可接入（Ollama/LM Studio/vLLM/MLX）
- 兼容 .voidrules、AGENTS.md、CLAUDE.md、.cursorrules、.windsurfrules
- 上下文超限时自动摘要旧消息以延续长线程

## 适用场景

- 在不经第三方服务器的前提下用自有 API key 做代码补全与对话
- 在 Apple Silicon 上用 MLX/Ollama 本地模型辅助编码
- 从 Cursor/Windsurf/VS Code 迁移设置与扩展继续工作
- 让 Agent 执行跨文件的代码修改并逐个确认 diff

## 场景标签

`代码生成` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Kodia is an AI code editor built on VS Code. It started as a fork of Void, the open-source alternative to Cursor.
> L7: You bring the models: Kodia talks directly to the providers you configure, or to models running on your machine, wit
> L20: - **Local models**: Ollama, LM Studio and vLLM, plus MLX on Apple Silicon.

## 星数曲线

```mermaid
xychart-beta
    title "jcommaret/kodia 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-16", "2026-11-26", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 32 --> 42
    line [33, 36, 37, 39, 40, 41, 41]
```

2026-11-07 33 → 2026-12-07 41（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `bcf6293b7e6d` · [字段定义](../../DATASET.md)*
