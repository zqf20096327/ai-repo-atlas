# Josue-rg/unity-agent-skills

⭐ 4 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/Josue-rg/unity-agent-skills) · 个人维护

**教 AI 编码代理正确构建 Unity 项目的 Markdown 技能包**

一组纯 Markdown 格式的 SKILL.md 技能文件，指导 Claude Code、Cursor、opencode、Codex 等可读文件的 AI 代理按规范构建 Unity 项目，覆盖场景层级、Prefab、C# 脚本架构、物理、渲染、UI、动画音频等 14 个已完成技能，按 8 章+1 项横向契约组织。采用渐进式披露机制：入口文件短小、参考资料按需加载以控制上下文。附带 Windows 安装脚本、只读 Editor 审计脚本与带评分标准的评测。状态为早期开发，Unity 6 为主要目标。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 14 个已完成技能按 8 章+1 横向契约组织，纯 Markdown 无厂商锁定
- 渐进式披露：短 SKILL.md 入口+按需加载 references 深层材料
- samples/ 下脚本在 Unity 6000.6.0f1 批处理模式验证可编译
- tools/unity-audits 提供只读 Editor 审计脚本（层级/Prefab/层/UI）

## 适用场景

- 让 Claude Code/Cursor 等代理按资深开发者规范生成 Unity 场景与脚本
- 为 Unity 项目建立 AI 编码代理遵循的结构与 C# 约定标准
- 用附带审计脚本检查 AI 生成场景的常见问题

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L5: A pack of focused skills that teach AI coding agents — Claude Code, Cursor, opencode, Codex, and anything that reads
> L7: Not a plugin. Not an MCP server. Skills are plain Markdown instructions, so they work with any agent that can read a
> L25: Each skill covers one domain with one main decision, with a short `SKILL.md` at the top and deeper material in `ref

## 星数曲线

```mermaid
xychart-beta
    title "Josue-rg/unity-agent-skills 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2026-12-18 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `78b825f0f2a6` · [字段定义](../../DATASET.md)*
