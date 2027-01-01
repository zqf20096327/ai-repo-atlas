# IvanMurzak/ai-game-dev-plugin

⭐ 14 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/IvanMurzak/ai-game-dev-plugin) · [官网](https://ai-game.dev) · 个人维护

**让 AI 编码代理创建并驱动 Unity/Unreal/Godot 项目开发的插件与技能集**

为 Claude Code、Codex、Cursor、Gemini CLI 四种编码代理提供插件与技能：代理可创建引擎项目、安装引擎插件、登录 ai-game.dev、打开编辑器并接入 MCP 工具，之后在真实编辑器内构建游戏场景、对象、脚本、测试与截图。每个引擎（Unity/Unreal/Godot）对应一个插件与一个技能，引擎 CLI 通过 npx 运行、无需全局安装，代理需验证编辑器连接成功后才报告成功。要求 Node.js 20.19+、对应引擎版本、.NET SDK 与 ai-game.dev 免费账户。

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

- 支持 Claude Code、Codex、Cursor、Gemini CLI 四种代理接入
- Unity/Unreal/Godot 三引擎各一个 MCP 插件与技能
- 引擎 CLI 通过 npx 运行，全局无安装
- 代理验证编辑器就绪并连接后才报告成功

## 适用场景

- 用一句提示词让代理完成游戏项目创建、插件安装与编辑器连接
- 让 AI 代理在 Unity/Unreal/Godot 真实编辑器中构建场景与脚本
- 多代理工作流下共用同一引擎插件来源

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: AI Game Developer, plugins and skills: your AI coding agent creates a Unity, Unreal Engine or Godot project and conn
> L56: 6. **Wire MCP**: `setup-mcp <agent-id>` (`claude-code`, `codex`, `cursor` or `gemini`) registers the
> L67: - **Node.js 20.19+ or 22.12+** (the CLIs run through `npx`).

## 星数曲线

```mermaid
xychart-beta
    title "IvanMurzak/ai-game-dev-plugin 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-30", "2027-01-01"]
    y-axis "stars" 9 --> 15
    line [10, 11, 12, 14, 14]
```

2026-12-09 10 → 2027-01-01 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `1110fd411bd7` · [字段定义](../../DATASET.md)*
