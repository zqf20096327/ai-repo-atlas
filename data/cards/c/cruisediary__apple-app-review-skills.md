# cruisediary/apple-app-review-skills

⭐ 21 · Swift · MIT · 推送 2026-12-26 · [GitHub](https://github.com/cruisediary/apple-app-review-skills) · 个人维护

**面向 iOS/macOS 开发者的 Claude Code App Store 审核风险检查技能集**

将 Apple App Store 审核指南与开发者社区报告的真实拒审案例编码为 31 个 Claude Code 技能、5 个 agent 与 6 个 slash 命令。提交前在 Claude Code 中运行全量或定向审计（iPad 布局、权限、隐私、UGC、IAP、元数据等），输出按优先级排序的拒审风险报告；技能按 SKILL.md 格式组织，可单独复用到自定义 agent。通过 git clone 后运行 install.sh 安装到 ~/.claude/，支持项目级安装与卸载脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 31 个技能覆盖 App Store 审核指南全部 5 个章节
- 基于 Stack Overflow、Apple Developer Forums、RevenueCat Community 等来源的真实拒审案例构建
- 提供 /appstore-full-audit 全量审计与按类别的定向审计命令
- 技能原子化可组合，支持用户级与项目级安装及 CLAUDE_CONFIG_DIR 自定义路径

## 适用场景

- App 提交前在 Claude Code 里跑一遍全量审核风险检查
- 订阅付费墙/权限请求等具体功能改动后的定向合规审计
- 把单个技能嵌入自己团队的 CI 前检查 agent

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: > A curated collection of Claude Code skills and agents to eliminate App Store rejections — built from **real-world 
> L15: This project encodes Apple's full App Store Review Guidelines — combined with **dozens of real developer rejection 
> L75: Skills are grouped by category in this repo but installed flat, because Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "cruisediary/apple-app-review-skills 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-10", "2026-12-28"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-29 20 → 2026-12-28 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f3a21e60e15a` · [字段定义](../../DATASET.md)*
