# neokrasav4ik/aibrush

⭐ 190 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/neokrasav4ik/aibrush) · 个人维护

**供 AI 模型逐笔作画的绘画引擎，模拟颜料与笔毛物理**

一个供 AI 模型调用的 Python 绘画引擎：每一笔由笔毛、颜料与压力构成，支持油画（Kubelka–Munk 湿画法混色、颜料沿笔画消耗）、炭笔、赭石、铅笔（2H–8B）、色粉等干性媒介，含画刀、泼洒流淌、图层干燥、亚麻布纹与纸张纹理模拟。提供逐笔数值报告、日志与逐位可复现回放。API 名称与文档为俄语。需 Python 3.10+、NumPy、SciPy，示例需 Pillow。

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

- 逐笔构建于笔毛/颜料/压力模拟之上，湿画法混色采用 Kubelka–Munk 模型
- 九种笔刷预设及画刀、抹布、遮蔽胶带等工具
- 日志回放逐位可复现：回滚、存档、崩溃恢复、编辑过去笔画
- 多核一致结果，输出 16-bit PNG、分层 PNG、颜料厚度图

## 适用场景

- 让 LLM agent 逐笔在数字画布上创作油画或素描
- 以 AI 复现照片或特定画家风格的绘制过程
- 研究非真实感渲染与笔刷/颜料物理模拟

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `5f28b6aea61b` · [字段定义](../../DATASET.md)*
