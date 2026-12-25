# IsaacEryn/humanizer-ko

⭐ 83 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/IsaacEryn/humanizer-ko) · 个人维护

**去除韩语文本中 AI 写作痕迹的 agent 技能**

基于 blader/humanizer 重设计的韩文版 agent 技能，运行产物为单个 SKILL.md 纯 Markdown 文件。覆盖 40 个韩语特有的 AI 写作模式，包括双重被动、翻译腔、语体混用、助词/复数滥用等，并附口语稿、学术论文、小说、长文四类体裁参考文件。判定以模式集群为单位避免误报，重写时禁止编造原文没有的事实，支持提供用户自己的文本样本做文风校准。通过 skills CLI、Claude Code 插件或 git clone 手动三种方式安装。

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

- 40 个韩语特有 AI 写作模式的检测与改写规则（含 7 个学术原稿模式）
- 口语稿/学术/小说/长文四种体裁的参考文件（references/*.md）
- 禁止事实捏造：重写不添加原文没有的名称、数字、出处
- 支持用户文本样本做个人文风校准，样本习惯优先于技能规则

## 适用场景

- 把 ChatGPT/Claude 生成的韩文初稿改写得更像人写的
- 翻译英文文档后清除残留的韩语翻译腔
- 学术论文投稿前去除 AI 润色留下的痕迹而不改变规范文体
- 公告文、公文写作中只清理 AI 痕迹保留正式文体

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: 한국어 텍스트에서 AI 생성 글의 티를 찾아 제거하는 에이전트 스킬입니다. blader/humanizer를 바탕으로 패턴 전체를 한국어에 맞게 다시 설계했고, 지금은 40개 패턴을 다룹니다. 순수 Markdo
> L5: **English:** A portable agent skill that removes signs of AI-generated writing from **Korean** text. Derived from bl
> L38: npx skills add IsaacEryn/humanizer-ko --global

## 星数曲线

```mermaid
xychart-beta
    title "IsaacEryn/humanizer-ko 星数(近 17 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 49 --> 86
    line [52, 53, 52, 53, 55, 56, 57, 59, 61, 62, 72, 78, 79, 80, 82, 83, 83]
```

2026-11-26 52 → 2026-12-25 83（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `97ba5dc78728` · [字段定义](../../DATASET.md)*
