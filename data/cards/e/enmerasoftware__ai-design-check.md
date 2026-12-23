# enmerasoftware/ai-design-check

⭐ 299 · HTML · MIT · 推送 2026-12-20 · [GitHub](https://github.com/enmerasoftware/ai-design-check) · [官网](https://www.npmjs.com/package/@enmera/ai-design-check) · 组织维护

**为 AI 生成界面提供 147 条设计规则与零依赖检查器**

面向使用 Claude Code、Cursor、Codex 等 agent 构建界面的开发者：提供 147 条设计规则和一个无依赖、无 API key 的检查器，可检测界面中的 AI 生成痕迹并给出修复。它读取 React/Vue/Svelte/Laravel Blade/HTML（Tailwind、Bootstrap 或纯 CSS）以及 SwiftUI、Jetpack Compose、Flutter、React Native 项目；多数检查与机械修复无需 agent，redesign 命令则调用用户的 agent 在 git 分支上分阶段重设计并逐遍校验；可选 --images 参数调用 OpenAI 或 Gemini 生成图片。提供英文与土耳其文规则文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 147 条规则，68 条读代码、61 条读运行页面，33 条标记为需人工 review
- 检查与机械修复无依赖、无 API key，通过 npx 运行
- scan 在本机 Chrome 中读取运行页面的真实对比度、尺寸、遮挡与脚本错误
- redesign 调用 Claude Code/Codex 在 git 分支上分阶段应用修复并验证

## 适用场景

- 检查 AI agent 生成的界面是否带有生成痕迹并修复
- 在 CI 或 pull request 中输出界面规则违规报告（--format github）
- 统计项目中的按钮、输入框、标题等组件数量（inventory）
- 为新产品生成起始的字体、字号与颜色系统（system）

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: For anyone building with Claude Code, Cursor or Codex: 147 design rules, a checker with no dependencies and no API k
> L41: npx skills add enmerasoftware/ai-design-check
> L115: `redesign` is the one part that needs your agent (Claude Code or Codex), because deciding what a page should show 

## 星数曲线

```mermaid
xychart-beta
    title "enmerasoftware/ai-design-check 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-21", "2026-12-23"]
    y-axis "stars" 277 --> 301
    line [279, 284, 289, 290, 291, 292, 294, 296, 297, 298, 299]
```

2026-11-24 279 → 2026-12-23 299（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `4e0f152e3335` · [字段定义](../../DATASET.md)*
