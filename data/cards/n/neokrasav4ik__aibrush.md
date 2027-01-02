# neokrasav4ik/aibrush

⭐ 190 · Python · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/neokrasav4ik/aibrush) · 个人维护

**供 AI 模型逐笔作画的 Python 绘画引擎，模拟笔毛与颜料物理**

从 Python 逐笔构建画作的引擎：每笔由笔毛、颜料与压力组成，支持油画、水粉、丙烯及炭笔、赭石、铅笔、色粉等干性介质，含湿画混合（Kubelka–Munk）、颜料耗尽、笔刷变脏、图层干燥、倒流泼溅、亚麻布纹与纸面纹理等模拟。每次落笔输出数值报告，全部动作写入日志并可逐位回放。面向 AI 模型使用者：把仓库链接或文档放进模型上下文即可让模型操作。API 名称与文档为俄文，需 Python 3.10+、NumPy、SciPy。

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

- 笔毛级笔画模拟：9 种笔刷预设与调色刀，湿中湿按 Kubelka–Munk 混色
- 干性介质模拟：炭粉、铅笔 2H–8B、色粉的压感、倾斜与纸纹落尘
- 颜料物理：干燥时钟、层间干燥状态、倒流泼溅与刮刀削平
- 操作日志可逐位回放，支持回滚与崩溃后继续

## 适用场景

- 让 LLM agent 用 Python 调用引擎逐笔完成一幅画
- 以照片为底层让模型在其上重绘
- 研究非真实感渲染与笔刷物理模拟

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **For people:** to let a model use the engine, give it a link to this repository, or download the latest version and
> L5: **For models:** a painting engine for AI models. Paintings are created from Python, and every stroke is built from b

## 星数曲线

```mermaid
xychart-beta
    title "neokrasav4ik/aibrush 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 186 --> 192
    line [187, 188, 189, 190, 191, 190, 190]
```

2026-12-21 187 → 2027-01-02 190（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `1b66dd49da1c` · [字段定义](../../DATASET.md)*
