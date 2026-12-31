# Multimedia-Semantic-Analytics-Lab/SAMTok-v2

⭐ 20 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/Multimedia-Semantic-Analytics-Lab/SAMTok-v2) · [官网](https://samtok-v2.harboryuan.workers.dev/) · 组织维护

**把图像区域编码为 token 的多模态分割模型库**

官方实现仓库：提供一个灵活提示的对象分词器（基于 SAM 2.1 Hiera-L 与 2×2,048 残差 VQ 码本），将点、框或掩码提示编码为两个离散 token，使未修改的 Qwen3.5/Qwen3.8 多模态模型通过标准 next-token prediction 完成像素级分割、区域理解、密集 grounding 描述与通用 VQA。配套发布 DenseWorld-v2 数据集（11.2M 图像、1.01B 掩码）、0.8B–27B 模型、Re-RES 与 DGC-Bench 两个基准，并提供推理、评测与多阶段训练脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 点/框/掩码提示编码为两 token 并解码回像素掩码
- DenseWorld-v2：11.2M 图像、1.01B 掩码与密集 grounding 描述
- 0.8B–27B 五档模型，支持 RES/GRES/MRRS/DGC/REGC/VQA
- Re-RES 与 DGC-Bench 两个基准及评测流程

## 适用场景

- 对图像指定区域做指代表达分割与区域描述
- 基于自定义数据复现/扩展多阶段训练流程
- 在 RefCOCO 类基准上评测密集 grounding 能力

## 场景标签

`模型评测` `多模态` `目标检测` · 领域:评测与运维

## 证据(README 行号)

> L9: SAMTok-v2 represents any image region with two discrete tokens (`<|mt_start|><|mt_XXXX|><|mt_YYYY|><|mt_end|>`), ena
> L13: - **Flexible-prompt object tokenizer (`t2d2k2048`).** Built on SAM 2.1 Hiera-L with a 2×2,048 residual VQ codebook;

## 星数曲线

```mermaid
xychart-beta
    title "Multimedia-Semantic-Analytics-Lab/SAMTok-v2 星数(近 8 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-19", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 12 --> 21
    line [13, 14, 15, 17, 18, 19, 20, 20]
```

2026-12-12 13 → 2026-12-31 20（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `62bb3cc71f07` · [字段定义](../../DATASET.md)*
