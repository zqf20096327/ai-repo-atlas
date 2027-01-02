# mankidev/antialgorithm

⭐ 2,818 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mankidev/antialgorithm) · 个人维护

**让 agent 创作时避开平庸首选的技能：命名/创意/海报/UI**

面向 agent 创作工作的技能包：在命名、故事、游戏创意、海报、UI 等任务中，先让模型说出其默认的、最平庸的选择，再基于项目本身给出偏离该默认选择的理由。附带四个 Python 脚本：seed.py 用系统随机性生成视觉/文本/创意种子起点，moves.py 记录已用的偏离手法避免重复，rough.py 扰动 SVG 直线与间距营造手作感，check.py 渲染并检查 SVG 中的文字溢出、遮挡与对比度问题。默认自动加载，可通过修改 SKILL.md 改为按名调用。脚本依赖 Python 3、numpy、Pillow 及 cairo。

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

- 让模型显式说出默认选择并给出基于项目的偏离理由
- seed.py 用系统随机性生成起点，跨会话记录历史避免重复
- rough.py 与 check.py 提供 SVG 手作感扰动与文字排版检查
- 支持 Codex、Cursor、Claude Code 等多种 agent 安装

## 适用场景

- 为产品或游戏起名字时避开常见默认答案
- 生成海报、UI 等视觉设计稿时突破常规布局
- 配合 Claude Code 以插件方式在创意任务中使用

## 场景标签

`AI 写作` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: Agent skill for creative work: names, story, game ideas, posters, UI. It makes the model name its first, most avera
> L21: The skills CLI puts it where your agent reads skills, for Codex, Cursor, OpenCode, Claude Code and others:

## 星数曲线

```mermaid
xychart-beta
    title "mankidev/antialgorithm 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1019 --> 2915
    line [1177, 1230, 1248, 1278, 1301, 1333, 1344, 1355, 1363, 1377, 1422, 1489, 1584, 1754, 1884, 1981, 2084, 2148, 2205, 2251, 2294, 2393, 2481, 2642, 2695, 2757, 2757]
```

2026-12-04 1,177 → 2027-01-02 2,757（+1,580）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 low · 依据 README sha `c12935e9bab3` · [字段定义](../../DATASET.md)*
