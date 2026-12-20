# mostafaibrahem847-sudo/Professional-Github-profile-skill

⭐ 6 · MIT · 推送 2026-12-15 · [GitHub](https://github.com/mostafaibrahem847-sudo/Professional-Github-profile-skill) · 个人维护

**供编码 Agent 生成 GitHub 个人 README 动画 SVG 卡片的技能包**

一个仅含指令的 Agent 技能（SKILL.md + references + prompts），指导 Agent 为 GitHub 个人主页 README 生成 17 张动画 SVG 卡片（页头、贡献热力图、语言网格、统计塔等），每卡提供深浅两主题，圆角方块绘制、内嵌字体与 CSS 动画，适配 GitHub 图片沙箱。数据来自 GitHub GraphQL API，无 token 时回退带徽章的示例数据；配套 Node 脚本负责抓取、渲染与尺寸校验，另有 GitHub Action 每日刷新。面向使用 Claude Code、opencode、Codex、Cursor 等技能型 Agent 的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 张卡片 × 2 主题由单个 JSON 配置驱动
- 自包含 SVG：内嵌 base64 字体子集与 CSS keyframes，适配 GitHub 沙箱
- sharp 渲染校验每张 SVG 尺寸是否符合规格
- 6 个复制即用的工作流 prompt（建站/加卡/改风格/换头像/换配色/发布）

## 适用场景

- 为个人 GitHub 主页生成动画 SVG 卡片式 README
- 让编码 Agent 代为构建和维护个人资料页
- 每日自动刷新贡献统计并按变更提交

## 场景标签

 · 领域:开发者工具/个人主页

## 证据(README 行号)

> L71: The skill is instruction-only: `SKILL.md` plus on-demand `references/` and `prompts/`. Clone it straight into your 
> L10: **An agent skill for building a GitHub profile README as a stack of animated SVG cards — every portrait, logo, char

## 星数曲线

```mermaid
xychart-beta
    title "mostafaibrahem847-sudo/Professional-Github-profile-skill 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-17 5 → 2026-12-20 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `cda54fbb2669` · [字段定义](../../DATASET.md)*
