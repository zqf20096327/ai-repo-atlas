# timmzak/ReText

⭐ 21 · Python · 推送 2026-10-28 · [GitHub](https://github.com/timmzak/ReText) · [官网](https://arxiv.org/abs/2602.05785) · 组织维护

**面向科研人员的跨域行人重识别训练方法与发布资源**

WACV 论文 ReText 的官方仓库：该方法在训练阶段用描述性自然语言文本为行人重识别模型提供语义监督，联合学习身份判别、图文对齐与文本引导的图像重建；推理时仅使用动量图像编码器，不需要文本编码器或重建解码器。仓库发布五个数据集（CUHK-SYSU/CUHK03/Market-1501/MSMT17/RandPerson）共 34.6 万余条生成的文本标注，以及基于 LLaVA-1.6-7B 微调的 VLM 权重与为自有图像生成描述的脚本；权重经 Git LFS 存储，README 未给出训练或评测的安装运行步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 发布约 34.6 万条多粒度生成的行人描述文本标注（JSON 格式，不含原图）
- 发布基于 LLaVA-1.6-7B 微调的 VLM 权重及图像描述生成脚本
- 架构由 ViT-Base 图像编码器、EMA 动量编码器、BERT-Base 文本编码器与图像解码器组成
- 提供 Mt/MSt 两种训练配置及跨域 Rank-1/mAP 结果表

## 适用场景

- 为跨域行人重识别研究复现论文中报告的基准结果
- 下载生成文本标注扩充自己的行人重识别训练数据
- 用发布的 VLM 权重为自己的行人图像批量生成描述

## 场景标签

`科研工具` `微调` `目标检测` · 领域:学习与行业

## 证据(README 行号)

> L10: **Accepted by WACV 2027** · Paper (arXiv)
> L20: ReText learns person representations that generalize to unseen camera domains without retraining. It uses descripti
> L92: |Generated textual annotations|GitHub · Hugging Face|

## 星数曲线

```mermaid
xychart-beta
    title "timmzak/ReText 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-21 21 → 2026-12-20 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8ca1b5e8bf05` · [字段定义](../../DATASET.md)*
