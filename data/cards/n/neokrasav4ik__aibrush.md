# neokrasav4ik/aibrush

⭐ 190 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/neokrasav4ik/aibrush) · 个人维护 · 中文 README

**供 AI 模型逐笔作画的 Python 绘画引擎**

从 Python 逐笔构建画面的绘画引擎，每笔由模拟笔毛、颜料与压力组成。当前版本支持油画与干性画材（炭笔、赭红、2H-8B 石墨铅笔、色粉），含 Kubelka–Munk 湿画混色、调色刀、流体倾倒、图层干燥、画布纹理等机制；提供笔触数值报告、动作日志与可复现回放。API 与文档为俄语。需要 Python 3.10+、NumPy、SciPy，示例另需 Pillow。面向让模型使用的使用者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九种笔刷预设与调色刀，可改任意笔刷参数
- Kubelka–Munk 湿画混色，颜料沿笔画消耗、笔刷变脏
- 日志回放逐位复现画布，支持回滚与崩溃后恢复
- 16-bit PNG、逐层 PNG 与颜料厚度图输出

## 适用场景

- 让 LLM agent 通过 Python 调用逐笔生成油画或素描
- 以照片为底层进行覆盖式绘画
- 对笔触与画材物理效果做程序化模拟研究

## 场景标签

 · 领域:AI 创作/绘画工具

## 证据(README 行号)

> L3: **For people:** to let a model use the engine, give it a link to this repository, or download the latest version and
> L5: **For models:** a painting engine for AI models. Paintings are created from Python, and every stroke is built from b
> L26: The API names and docs are in Russian; models read them without trouble.

## 星数曲线

```mermaid
xychart-beta
    title "neokrasav4ik/aibrush 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 186 --> 192
    line [187, 188, 189, 190, 191, 190, 190]
```

2026-12-21 187 → 2027-01-01 190（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 low · 依据 README sha `5edb98eb089f` · [字段定义](../../DATASET.md)*
