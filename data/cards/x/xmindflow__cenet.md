# xmindflow/cenet

⭐ 41 · Python · 推送 2026-11-11 · [GitHub](https://github.com/xmindflow/cenet) · 组织维护

**医学图像分割模型 CENet 的 PyTorch 实现，供科研使用**

MICCAI 2025 论文 CENet 的官方 PyTorch 实现，覆盖心脏 MRI（ACDC）、腹部 CT（Synapse）与皮肤镜图像（HAM10000/PH2）多域分割。核心组件为跳跃连接中的 Dual Selective Enhancement Block 与解码器中的 Context Feature Attention Module。支持通过 PyTorch Hub 免克隆加载 Hugging Face 预训练权重直接推理，或按数据准备说明组织数据集后用 scripts/ 脚本训练与评估。声明模型仅供研究、不用于临床。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- PyTorch Hub 免克隆加载预训练权重并返回分割掩码
- DSEB 增强边界细节、CFAM 多尺度维持空间完整性
- 提供 ACDC/Synapse/HAM10000/PH2 四套数据的训练与评估脚本
- 预训练权重托管于 Hugging Face 与 Mega.nz

## 适用场景

- 复现 MICCAI 2025 CENet 论文的分割实验
- 在心脏 MRI、腹部 CT 或皮肤镜数据上训练/评估分割模型
- 加载预训练模型对新切片生成分割掩码

## 场景标签

`科研工具` `目标检测` · 领域:学习与行业

## 证据(README 行号)

> L15: A unified PyTorch implementation of **CENet**, our Context Enhancement Network for robust, high-resolution segmenta
> L25: Medical image segmentation, particularly in multi-domain scenarios, requires precise preservation of anatomical str

## 星数曲线

```mermaid
xychart-beta
    title "xmindflow/cenet 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-12", "2026-12-16", "2026-12-24", "2026-12-25"]
    y-axis "stars" 40 --> 44
    line [41, 42, 43, 42, 41, 41]
```

2026-11-26 41 → 2026-12-25 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `6f106581eff9` · [字段定义](../../DATASET.md)*
