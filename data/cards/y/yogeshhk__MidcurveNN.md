# yogeshhk/MidcurveNN

⭐ 45 · TeX · MIT · 推送 2026-12-28 · [GitHub](https://github.com/yogeshhk/MidcurveNN) · 个人维护

**面向研究者：用神经网络计算 2D 闭合多边形中曲线**

研究型项目，探索用三类方法（图像编码-解码、几何深度学习、文本/LLM）从 2D 闭合多边形计算其 midcurve（中曲线），输入为点集或连线集，输出可为开放或带分支的折线。仓库按 track 组织，每条 track 有独立 run.py，方法目录含 encoder-decoder、set transformer、QLoRA 微调等实现。作者以 Claude Code 协助推进研究，并诚实记录 legacy 数值存在 train/test 泄漏、已发布损失表无效等修正。项目自 2026 年 12 月起暂停，等待学生接手；环境依赖 conda（genai 环境）与 PyTorch。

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

- 三条独立研究路线：image_based、geometry_based、text_based（LLM）
- 各方法目录含 run.py 与 metrics.json 等结果产物，每 track 有 analysis_report.md 记录已知问题
- 公开论文与会议报告清单（viXra、CAD 会议/期刊、IEEE Xplore 等），并附对已发表数值的更正声明
- 提供 conda 环境配方 environment_genai.yml，已在 Windows 验证

## 适用场景

- 作为 MS/PhD 研究课题接手或扩展 midcurve 计算方法
- 对比图像、图几何与 LLM 三类表征在几何降维问题上的表现
- 复现或检验已有 midcurve 数据集与基准

## 场景标签

 · 领域:科研/计算几何与深度学习

## 证据(README 行号)

> L14: MidcurveNN is a project aimed at solving the challenging problem of finding the midcurve of a 2D closed shape using
> L22: - *Goal*: Given a 2D closed shape (closed polygon), find its midcurve (polyline, closed or open).
> L103: |`image_based`|simple_encoder_decoder, dense_encoder_decoder, cnn_encoder_decoder, denoiser_encoder_decoder, unet,

## 星数曲线

```mermaid
xychart-beta
    title "yogeshhk/MidcurveNN 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-28", "2027-01-02"]
    y-axis "stars" 43 --> 46
    line [44, 45, 45]
```

2026-12-03 44 → 2027-01-02 45（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `160ebeef27cd` · [字段定义](../../DATASET.md)*
