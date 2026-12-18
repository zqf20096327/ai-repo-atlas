# mankidev/antialgorithm

⭐ 1,584 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/mankidev/antialgorithm) · 个人维护 · 中文 README

**让 Agent 在创意工作中远离最平庸首选的技能**

一个面向创意类工作的 Agent 技能：使命名、故事、游戏点子、海报、UI 等任务中的模型先明确说出其最初的“平均”选择，再基于项目理由偏离它。附带 Python 脚本组：seed.py 从系统随机性生成起点并记录历史避免重复，moves.py 记录偏离默认答案的手法日志供模型读取避免复用，rough.py 扰动 SVG 线条营造手工感，check.py 检查 SVG 文本溢出/对比度/尺寸问题。脚本需 Python 3，check.py 另需 numpy、Pillow 与 rsvg-convert 或 cairosvg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 先指认模型最“平均”的首选，再带理由偏离的创意工作流
- seed.py 随机种子机制，跨会话去重并支持固定轴位
- rough.py 对 SVG 做手工风格扰动，check.py 检查文字溢出/对比度/尺寸
- 通过 skills CLI、git clone 或 Claude Code 插件方式安装

## 适用场景

- 给产品或项目起一个不那么雷同的名字
- 生成海报/UI 等 SVG 视觉作品时避免模板化结果
- 为游戏或故事寻找偏离常规套路的创意点子

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L13: Agent skill for creative work: names, story, game ideas, posters, UI. It makes the model name its first, most avera
> L19: ## Install
> L45: The scripts need Python 3. `check.py` also needs numpy, Pillow and `rsvg-convert` (or the cairosvg package).

## 星数曲线

```mermaid
xychart-beta
    title "mankidev/antialgorithm 星数(近 24 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 466 --> 1685
    line [567, 601, 688, 774, 878, 898, 919, 954, 1008, 1065, 1129, 1177, 1230, 1248, 1278, 1301, 1333, 1344, 1355, 1363, 1377, 1422, 1489, 1584]
```

2026-11-21 567 → 2026-12-18 1,584（+1,017）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `b653fffb90ac` · [字段定义](../../DATASET.md)*
