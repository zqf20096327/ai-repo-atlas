# EL4CTEO/godot-skills

⭐ 121 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/EL4CTEO/godot-skills) · 个人维护

**面向 AI 编码代理的 23 个 Godot 4.8 技能集**

为 AI 编码代理（Claude Code、Codex、OpenCode、Gemini CLI、Copilot、Cursor）提供的 23 个 Godot 4.8 技能，覆盖 GDScript 与 C#/.NET。机制：代理从用户已安装的引擎查询精确 API、通过 Godot 本体安全编辑场景，并以真实编译、测试和导出运行做校验；代码示例均由测试套件在 Godot 4.8 上编译。安装支持 Claude Code/Codex 插件市场、npm 安装器或克隆仓库运行脚本，写入 ~/.claude/skills 与 ~/.agents/skills。限制：要求 Godot 4.8 与 Python 3.9+，C# 需 .NET 10 SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 23 个技能覆盖 2D/3D、物理、动画、着色器、联网、导出等主题
- 从用户已安装引擎查询精确 API 并安全编辑场景
- 以真实编译/测试/导出运行校验，示例经 Godot 4.8 编译
- 2.0 版提供 4.7→4.8 迁移扫描器

## 适用场景

- 让 Claude Code/Cursor 等代理按 Godot 4.8 API 写 GDScript 或 C# 代码
- 让代理通过 Godot 本体安全修改场景文件
- 排查升级到 4.8 后的 C# 构建错误
- 代理执行迁移扫描完成 4.7→4.8 升级

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: # Godot Agent Skills
> L12: 23 Godot **4.8** skills for AI coding agents (Claude Code, Codex, OpenCode, Gemini CLI, Copilot, Cursor), GDScript 
> L14: Agents look up exact APIs from **your installed engine**, edit scenes safely through Godot itself, and verify with 

## 星数曲线

```mermaid
xychart-beta
    title "EL4CTEO/godot-skills 星数(近 24 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 58 --> 124
    line [63, 66, 67, 68, 74, 77, 79, 81, 85, 88, 91, 93, 95, 96, 97, 98, 101, 103, 106, 107, 114, 116, 119, 119]
```

2026-12-04 63 → 2027-01-02 119（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `96249946bfc7` · [字段定义](../../DATASET.md)*
