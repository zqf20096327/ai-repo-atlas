# felimet/mathtype-for-word

⭐ 34 · HTML · MIT · 推送 2026-12-21 · [GitHub](https://github.com/felimet/mathtype-for-word) · 个人维护 · 中文 README

**让 AI Agent 在 Word/PPT 中创建可编辑 MathType 公式的技能与 MCP 服务器**

以 AI Agent 技能、Codex/Claude 插件和本地 MCP 服务器三种形态提供，调用 Windows 桌面版 MathType 7 与 Office COM，在 Word 中生成可编辑的 Equation.DSMT4 公式对象、原生公式编号与动态交叉引用，在 PowerPoint 中经隐藏 Word 转换文档生成居中浮动公式。要求 Windows 10/11、桌面版 Word/PowerPoint、Python 3 标准库与 PowerShell 7；扫描-标记-渲染流程全程后台静默运行，不接管桌面 UI。MathType 与 Office 为专有软件，需用户自备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成可编辑 Equation.DSMT4 对象，而非图片或 Unicode 公式
- Word 原生公式编号 (1) 与 MathType 动态交叉引用
- 同一能力以技能/插件/MCP 三种形态接入 Codex、Claude Code、Claude Desktop、ChatGPT
- Agent 静默后台运行约束：不弹窗、不抢焦点、不自动化可见 UI

## 适用场景

- 在学术论文 DOCX 中批量插入带编号的 MathType 公式与交叉引用
- 让 Claude Code/Codex 代为编辑含公式的 Word 与 PPT 文档
- 为已有手稿中的纯文本数学做内联/编号/引用分类标记

## 场景标签

 · 领域:办公自动化/学术写作

## 证据(README 行号)

> L7: An installable AI Agent skill, Codex/Claude plugin, and MCP server for creating editable MathType 7 equations in Mic
> L15: - Creates genuine, editable `Equation.DSMT4` objects instead of Word OMath, images, or typed Unicode equations.
> L26: - Microsoft Word and PowerPoint desktop with COM automation.

## 星数曲线

```mermaid
xychart-beta
    title "felimet/mathtype-for-word 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-23", "2026-12-25"]
    y-axis "stars" 23 --> 35
    line [24, 25, 27, 28, 29, 30, 31, 32, 33, 34]
```

2026-11-26 24 → 2026-12-25 34（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4234a7538ce8` · [字段定义](../../DATASET.md)*
