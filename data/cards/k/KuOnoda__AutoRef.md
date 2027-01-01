# KuOnoda/AutoRef

⭐ 45 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/KuOnoda/AutoRef) · 组织维护

**论文代码库：自动优化多参考图像生成的编排程序**

ICLR 2027 论文 AutoRef 的官方实现。方法保持图像生成器与推理模型冻结不动，由编码代理迭代重写编排两者的 harness 程序：结合任务分离与束搜索，用 VLM 评分（Qwen3-VL-8B 判分器）排序候选。生成的 AutoRef-Harness 交付四种机制的三图流程：参考定位改写、结构多样草稿、失败感知选择、按抱怨修订。需 Python 3.10+ 与 48 GB CUDA GPU，搜索模式另需 Claude Code CLI 与带 GPU 的 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 免训练：生成器与推理模型冻结，仅优化外围 harness 程序
- 任务分离 + 束搜索应对 VLM 评分噪声，保留多个候选
- harness 可跨参考数与模型（4B/9B、Qwen-Image-Edit）迁移而无需重优化
- 搜索在容器沙箱中运行，仅可见训练任务与历史

## 适用场景

- 为多参考文本到图像任务复现论文的 harness 优化流程
- 在 MultiBanana 基准上评测不同生成器（FLUX.2 klein、Qwen-Image-Edit）
- 让编码代理自动改写编排程序以提升生成质量

## 场景标签

`图像生成` `编码 Agent` `模型评测` `多模态` · 领域:编码与开发

## 证据(README 行号)

> L23: **AutoRef** is the first **harness optimization** method for image generation. Keeping both the image generator and
> L89: At each iteration, a coding agent (Claude Code) reads the search history and writes K = 4 new
> L71: python -m autoref.multibanana --split test                       # 133 held-out tasks, FLUX.2 [klein] 4B

## 星数曲线

```mermaid
xychart-beta
    title "KuOnoda/AutoRef 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 36 --> 46
    line [37, 38, 39, 41, 42, 43, 44, 45, 45]
```

2026-12-02 37 → 2027-01-01 45（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f1684ae4a811` · [字段定义](../../DATASET.md)*
