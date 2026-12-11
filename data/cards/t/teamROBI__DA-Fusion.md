# teamROBI/DA-Fusion

⭐ 10 · Python · MIT · 推送 2026-09-09 · [GitHub](https://github.com/teamROBI/DA-Fusion) · 组织维护

**面向机器人操作的 RGB-D 未见物体实例分割模型代码库**

ICRA 2025 论文的代码发布：用双 Swin Transformer 分支分别提取 RGB 与深度特征，在各阶段以可变形自注意力/交叉注意力融合，经 Mask Transformer 解码器输出类无关实例掩码，用于杂乱场景中未见物体分割。面向机器人抓取（如料箱拣选）的感知研究，提供 uv 环境脚本、训练/评估脚本、自建 OCBD 基准数据集及 OCID/OSD 上的评测指标。模型需 GPU 与 CUDA 环境训练。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双 Swin 分支 + 可变形自/交叉注意力逐阶段融合 RGB 与深度
- Mask Transformer 解码器生成类无关实例掩码
- 自建 OCBD 顶视料箱拣选基准数据集
- 提供一键环境脚本与训练/评估命令

## 适用场景

- 料箱/货架拣选机器人的未见物体实例分割研究
- 复现论文在 OCID/OSD/OCBD 上的评测结果
- 基于该模型开展 RGB-D 融合分割的后续实验

## 场景标签

`目标检测` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L18: > **TL;DR:** DA-Fusion fuses RGB and depth at every backbone stage with deformable self- and
> L29: these limitations, we propose **DA-Fusion**, a deformable attention-based RGB-D fusion Transformer
> L41: DA-Fusion extracts features from the RGB and depth inputs through two parallel Swin Transformer

## 星数曲线

```mermaid
xychart-beta
    title "teamROBI/DA-Fusion 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-11"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-05 10 → 2026-12-11 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `fb651d948f61` · [字段定义](../../DATASET.md)*
