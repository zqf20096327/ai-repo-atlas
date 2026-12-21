# Zhao73/xiaoshuo-studio

⭐ 10 · TypeScript · MIT · 推送 2026-06-01 · [GitHub](https://github.com/Zhao73/xiaoshuo-studio) · 个人维护 · 中文 README

**长篇小说创作的本地工作台：canon 记忆与 skill 写作流**

基于 Next.js 的本地小说创作工作台，提供深度建书向导（逐题问答生成项目、canon seed、首卷方案与第 1 章 brief）、结构化 canon 记忆层（人物、时间线、伏笔、世界规则）、参考小说导入与风格分析、章节连续性检查，以及以 `xiaoshuo-studio` 总入口 skill 路由到多个子 skill 的工作流。支持将 skill bundle 导出/一键安装到 Codex 与 Claude Code（默认写入 ~/.codex/skills 或 ~/.claude/skills），要求本地已安装并登录 Codex CLI。MIT 许可，含 CI 与 lint/test/build 验证门禁。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- canon 记忆层结构化存储人物、时间线、伏笔与世界规则
- 参考小说导入、切章、风格分析与混合风格卡
- 总入口 skill 聚合 9+ 子 skill 并按请求路由
- 支持 Codex 与 Claude Code 两种目标的 skill 导出与一键安装

## 适用场景

- 从一个模糊想法开始，一步步问答搭建小说项目
- 长篇连载时用 canon 和记忆层维持剧情连续性
- 导入本地收藏小说分析节奏、对白与推进方式
- 把写作工作流打包成 skill 分享给他人使用

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L8: 面向长篇小说创作的本地工作台：建书向导、剧情记忆、参考小说技法学习、章节规划、连续性检查、skill 聚合入口，都放在同一个项目里。
> L34: - Skill 聚合入口：只记 `xiaoshuo-studio`，它负责路由到合适的子 skill
> L63: |为 Claude Code 导出完整 skill bundle|`npm run skills:export -- --target claude --mode full-bundle`|

## 星数曲线

```mermaid
xychart-beta
    title "Zhao73/xiaoshuo-studio 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-21"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-12 10 → 2026-12-21 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `3ae8fba40f1d` · [字段定义](../../DATASET.md)*
