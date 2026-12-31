# adenaufal/anti-slop-writing

⭐ 160 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/adenaufal/anti-slop-writing) · 个人维护

**供写作者使用的可复用提示词指南，消除 AI 写作痕迹**

一份可复用的提示词/技能包，用于让 AI 写作与编辑更贴近作者本人的文风。提供 Full 与 Lite 两种版本、印尼语与英语两种语言，可导入为 `.skill` 包（Claude.ai、Gemini、ChatGPT 等支持导入的平台），或将 Lite 文本直接粘贴到对话/指令框使用。以 SKILL.md 文件夹形式分发，含 adapter（AGENTS.md/GEMINI.md/system-prompt.md）、references 参考资料与构建脚本；README 明确说明评估范围有限，不保证通过 AI 检测器。MIT 许可。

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

- 提供 Full/Lite 两档、印尼语/英语两种语言的技能包与文本指南
- 支持 .skill 包导入（Claude.ai、Gemini、ChatGPT）及 SKILL.md 本地安装（Claude Code）
- 提供 AGENTS.md、GEMINI.md、system-prompt.md 适配器与 references 参考资料
- 含构建与校验脚本 scripts/build_skills.py

## 适用场景

- 把 Lite 版提示词粘贴到聊天中，让 AI 按我的文风编辑草稿
- 把技能包导入 Claude.ai 或 ChatGPT 后在写作项目中复用
- 在 Claude Code 中以项目技能形式安装并配合写作任务使用

## 场景标签

`提示工程` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L7: anti-slop-writing adalah panduan yang bisa dipakai ulang untuk membantu AI menulis dan menyunting dengan lebih jelas
> L9: Anda bisa memakai teksnya langsung di percakapan menulis, atau mengimpor paket `.skill` jika platform Anda mendukung

## 星数曲线

```mermaid
xychart-beta
    title "adenaufal/anti-slop-writing 星数(近 9 点)"
    x-axis ["2026-10-18", "2026-12-10", "2026-12-14", "2026-12-19", "2026-12-22", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 150 --> 161
    line [151, 153, 154, 155, 156, 157, 158, 160, 160]
```

2026-10-18 151 → 2026-12-31 160（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f3e0ab501342` · [字段定义](../../DATASET.md)*
