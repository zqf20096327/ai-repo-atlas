# weijt606/anti-vibe-writing

⭐ 150 · Shell · MIT · 推送 2026-12-12 · [GitHub](https://github.com/weijt606/anti-vibe-writing) · 个人维护 · 中文 README

**中英文 AI 味去除写作技能：给 agent 一套去模板腔的改写规则**

以纯 markdown 规则文件（SKILL.md + references/ + assets/）形式分发的 agent 写作技能，不绑定特定 agent。功能是作为草稿完成后的最后一道编辑工序：去除模板化措辞、咨询腔、markdown 堆叠、破折号及 chat/search 模型残留标记，保留原意。支持中英文，提供三种模式：默认 clean、注入不规则质感的 human-texture、以及基于用户样本构建可复用 host profile 的 learning mode，另有推文/微博/博客/播客/报告等场景预设。明确声明不适用于从零写初稿、编造内容或绕过 AI 检测器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 markdown 规则集，任何能读文件或接受提示词的 agent 均可使用
- 中英文双轨模式规则，含中文翻译腔层（L152、L157 引证来源）
- 三种声音模式（clean / human-texture / learning）加场景预设组合
- 支持一键安装：Claude Code 插件命令或 gh skill install

## 适用场景

- 把明显 AI 味的中文推文改成真人语感
- 清洗 LLM 生成的 README、产品文档与落地页文案
- 用 learning mode 让系列内容保持一致的个人声音
- 先诊断文本为何读起来像 AI，再做轻度清理

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L14: An agent writing skill that removes the AI-generated feel from documents. Works in English and Chinese, with option
> L29: At its core this is just a set of markdown rules (`SKILL.md` + `references/` + `assets/`), not tied to any one agen

## 星数曲线

```mermaid
xychart-beta
    title "weijt606/anti-vibe-writing 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 136 --> 151
    line [137, 138, 139, 140, 141, 142, 148, 149, 150, 150]
```

2026-12-03 137 → 2027-01-01 150（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `efcf4dc8062a` · [字段定义](../../DATASET.md)*
