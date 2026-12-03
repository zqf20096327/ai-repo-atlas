# yogeshhk/MidcurveNN

⭐ 44 · TeX · MIT · 推送 2026-11-03 · [GitHub](https://github.com/yogeshhk/MidcurveNN) · 个人维护

**用神经网络求解2D闭合多边形中曲线的研究项目**

研究型项目，针对2D闭合多边形的中曲线（midcurve）计算问题，提供三条并行技术路线：图像（UNet/pix2pix等编码-解码网络）、图（set/graph transformer、Voronoi等）与文本/LLM（few-shot、QLoRA微调Qwen/Nemotron、CodeT5、Ludwig）。README 公开披露历史指标存在训练/测试泄漏，旧数据需以新划分重测；图路线已作为 MS/PhD 研究课题开放。运行依赖 conda 环境，需逐条轨道执行 run.py。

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

- 图像、图、文本/LLM 三条独立技术路线，各有 run.py 与结果文件
- 文本路线支持 few-shot 提示、QLoRA 微调、CodeT5、Ludwig 等多种方法
- 公开说明旧指标存在数据泄漏，新划分采用 leave-one-shape-out
- 图路线作为 MS/PhD 研究课题开放招募学生与共同指导者

## 适用场景

- 复现或扩展多边形中曲线的神经网络学习方法
- 比较图像、图、文本三种几何表示方式在同一几何问题上的表现
- 作为几何深度学习方向的研究生课题基础

## 场景标签

 · 领域:科研/计算几何与深度学习

## 证据(README 行号)

> L7: MidcurveNN is a project aimed at solving the challenging problem of finding the midcurve of a 2D closed shape using 
> L17: > **Status (November 2026): work has resumed as three independent tracks, each with its own `run.py`.**
> L21: > | Image | `src/image_based/` | New code, dataset and tests done; experiments partial | RESULTS_image.md |

## 星数曲线

```mermaid
xychart-beta
    title "yogeshhk/MidcurveNN 星数(近 4 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-12-03"]
    y-axis "stars" 42 --> 45
    line [44, 43, 44, 44]
```

2026-10-31 44 → 2026-12-03 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `d469add7bfe5` · [字段定义](../../DATASET.md)*
