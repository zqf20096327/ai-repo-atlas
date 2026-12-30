# neokrasav4ik/aibrush

⭐ 191 · Python · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/neokrasav4ik/aibrush) · 个人维护 · 中文 README

**供 AI 模型用 Python 逐笔作画的油画引擎**

面向 AI 模型的油画绘制引擎：画作由 Python 代码逐笔生成，每一笔由模拟的笔毛、颜料与压力构成，另提供调色刀、泼洒和画布纹理机制。附给模型的使用说明、参考手册（движок/СПРАВОЧНИК.md）与版本文件；同时收录一篇由 Claude 撰写的作画方法论建议，强调先构思后落笔、以笔画为决策单位而非像素填充。当前支持油画媒介，素描正在进行中，水粉、丙烯与水彩处于计划阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 Python 逐笔生成笔画，笔画由笔毛、颜料与压力构成
- 支持调色刀、泼洒与画布纹理模拟（基于 Kubelka-Munk 主题标签）
- 提供面向模型的用法说明与参考手册文档
- 当前为油画媒介，水粉/丙烯/水彩在计划中

## 适用场景

- 让 LLM agent 调用引擎逐笔创作数字油画
- 以指定画家风格临摹照片或构图
- 研究非真实感渲染与笔刷物理模拟

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **For people:** to let a model use the engine, give it a link to this repository, or download the latest version and
> L5: **For models:** an oil-painting engine for AI models. Paintings are created from Python, and every stroke is built f
> L7: Requires Python 3.10+, NumPy and SciPy; the examples also need Pillow (`pip install -r requirements.txt`).

## 星数曲线

```mermaid
xychart-beta
    title "neokrasav4ik/aibrush 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-24", "2026-12-28", "2026-12-30"]
    y-axis "stars" 186 --> 192
    line [187, 188, 189, 190, 191]
```

2026-12-21 187 → 2026-12-30 191（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `08a8624c97ff` · [字段定义](../../DATASET.md)*
