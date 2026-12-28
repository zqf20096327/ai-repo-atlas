# evanca/flutter-ai-rules

⭐ 686 · Shell · MIT · 推送 2026-12-26 · [GitHub](https://github.com/evanca/flutter-ai-rules) · 个人维护

**为 AI 编码 agent 提供 36 个 Flutter/Dart 技能与规则集**

将官方 Flutter、Dart、Firebase 及相关包文档整理为 36 个 SKILL.md 格式的技能，供 Claude Code、Codex、Cursor、Antigravity 等 AI 编码 agent 按任务情境自动加载；同时保留 legacy 的规则文件与合并包（含适配 Windsurf 6,000 字符上限的精简变体），并为 GitHub Copilot 提供 copilot-instructions/instructions 文件方案。内容定期从上游官方文档重新抓取，要求贡献附官方文档链接。安装支持 npx Skills CLI、各 agent 插件市场及手动复制/符号链接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 36 个技能仅源自官方文档，内容定期从上游重新抓取
- 通过 SKILL.md 描述由 agent 按任务情境自动加载
- 同时提供 Claude Code/Codex/Cursor/Antigravity 插件市场清单
- 保留 rules/ 与 combined/ 文件方案以覆盖不支持技能机制的工具

## 适用场景

- 让编码 agent 在写 Flutter 认证、状态管理代码时自动加载对应官方指引
- 为不支持 SKILL.md 的工具（如 GitHub Copilot）配置规则文件
- 按需安装单个技能（如 bloc、riverpod）辅助代码审查与测试

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: **36 Flutter and Dart skills your coding agent loads by itself, sourced only from official documentation.**
> L7: A skill is a folder with a `SKILL.md` file. Your agent reads the description, decides a task matches, and pulls in t

## 星数曲线

```mermaid
xychart-beta
    title "evanca/flutter-ai-rules 星数(近 14 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 675 --> 688
    line [676, 677, 678, 679, 678, 680, 681, 682, 683, 685, 686, 687, 686, 686]
```

2026-11-29 676 → 2026-12-28 686（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `2d6dfb9460fa` · [字段定义](../../DATASET.md)*
