# EL4CTEO/godot-skills

⭐ 67 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/EL4CTEO/godot-skills) · 个人维护

**给 AI 编码 agent 用的 27 个 Godot 4.7 技能包**

面向 Claude Code、Codex、Cursor 等 AI 编码 agent 的 Godot 4.7 技能集合，覆盖 GDScript 与 C#/.NET 两条技术栈，共 27 个技能，主题从核心 API、2D/3D、物理、着色器到导出 CI、迁移与 modding。机制上 agent 从本机安装的引擎查询精确 API、通过 Godot 本体安全编辑场景，并以真实编译、测试和导出运行做校验，示例代码均通过 4.7.2 测试套件编译。安装依赖 Godot 4.7+、Python 3.9+；C# 路径需 .NET 8+ SDK，且 4.x 的 C# 不支持 Web 导出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 27 个 Godot 4.7 技能，覆盖 GDScript 与 C#/.NET
- 从本机安装的引擎查询精确 API 并经 Godot 编辑场景
- 以真实编译、测试、导出运行做校验
- 安装器支持指定 agent（claude/codex/cursor 等）与项目目录

## 适用场景

- 让 AI agent 按 4.7 API 正确编写 GDScript 或 C# 代码
- 升级到 Godot 4.7 后让 agent 修复 C# 构建错误
- 用 agent 安全地编辑场景并跑编译测试验证

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L11: 27 Godot **4.7** skills for AI coding agents (Claude Code, Codex, OpenCode, Gemini CLI, Copilot, Cursor), GDScript 
> L13: Agents look up exact APIs from **your installed engine**, edit scenes safely through Godot itself, and verify with 
> L31: Installs to `~/.claude/skills` and `~/.agents/skills` (read by Codex, OpenCode, Gemini CLI, Copilot, Cursor). Optio

## 星数曲线

```mermaid
xychart-beta
    title "EL4CTEO/godot-skills 星数(近 13 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 0 --> 73
    line [4, 19, 32, 38, 45, 51, 53, 54, 56, 62, 63, 66, 67]
```

2026-11-20 4 → 2026-12-06 67（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `b0793a6dd569` · [字段定义](../../DATASET.md)*
