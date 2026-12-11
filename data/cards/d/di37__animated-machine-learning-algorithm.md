# di37/animated-machine-learning-algorithm

⭐ 31 · Python · 推送 2026-11-30 · [GitHub](https://github.com/di37/animated-machine-learning-algorithm) · [官网](https://di37.github.io/animated-machine-learning-algorithm/) · 个人维护

**ML 学习者的算法可视化教程库：观看 scikit-learn 模型训练与预测动画**

以真实 scikit-learn 模型为基础的教学项目：对 California Housing（回归）、Titanic（分类）、Wholesale customers（聚类）三个数据集训练 30 个模型，逐帧录制训练与推理过程，生成 91 个视频与 108 秒旁白课程（matplotlib + 带语音的 Manim）。每帧读取拟合后模型的真实参数（coef_、tree_、support_vectors_ 等），逐步演算每个预测并与 model.predict 输出核对。一条命令可重新生成任意视频，含测试守护；播放需访问其网站，本地重建需 Python 3.10+、scikit-learn、matplotlib 与 Manim。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 91 个视频，30 个模型，每帧为真实训练状态快照
- 从拟合估计器读取真实参数绘制模型内部结构
- 每个预测逐步演算并与 predict 输出核对后展示
- 一条命令重新生成任意视频，开源可复现

## 适用场景

- 学习单个算法的训练过程与预测原理
- 向利益相关者解释某个预测是怎么得出的
- 教学中直接使用现成的单算法课程视频
- 面试准备时回顾 20+ 算法的行为特点

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L44: Most explainers show you an *idea* of an algorithm. This shows you **the algorithm itself, running**.
> L48: |🎨 Hand-animated or idealised curves, drawn to look right|🔁 Every frame is a snapshot of a real scikit-learn model,
> L56: |👀 Watch-only|🛠️ Open source and reproducible: one command regenerates any video, and tests guard every rule|

## 星数曲线

```mermaid
xychart-beta
    title "di37/animated-machine-learning-algorithm 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-29", "2026-12-05", "2026-12-11"]
    y-axis "stars" 6 --> 33
    line [8, 19, 28, 29, 30, 31, 31]
```

2026-11-18 8 → 2026-12-11 31（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `31a6ab143bd1` · [字段定义](../../DATASET.md)*
