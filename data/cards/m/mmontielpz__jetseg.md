# mmontielpz/jetseg

⭐ 26 · Jupyter Notebook · CC-BY-SA-4.0 · 推送 2026-12-03 · [GitHub](https://github.com/mmontielpz/jetseg) · [官网](https://arxiv.org/abs/2305.11419) · 组织维护

**面向低功耗嵌入式 GPU 的实时语义分割研究模型**

JetSeg 是 2023 年的历史研究实现（存档状态），用 PyTorch 实现面向低功耗 GPU 嵌入式系统的实时语义分割：4 阶段 JetNet 编码器（JetBlock 单元，分级注意力 CBAM/SAM/ECAM）搭配改编的 RegSeg 解码器，以及组合式 JetLoss。论文报告在 NVIDIA Jetson AGX Xavier 上 39.9 FPS、1.125 GFLOPs。限制：不附预训练权重，结果为论文报告值未独立复现，数据加载器仅完整支持 CamVid，环境文件为 Linux 专用且含机器特定前缀需手动修改。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | CC-BY-SA-4.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JetNet 编码器（JetBlock、CDDC 膨胀深度可分离卷积、分级注意力）+ 改编 RegSeg 解码器
- 论文报告 Jetson AGX Xavier 上 39.9 FPS（1.125 GFLOPs），Jetson Nano 4GB 可运行
- 提供训练、测试、评估与性能剖析 CLI 脚本（延迟/FPS/FLOPs/参数量/内存指标）
- 无预训练权重，从头训练 15 epochs，无需模型压缩/预训练/数据增强

## 适用场景

- 在 Jetson 等嵌入式 GPU 上复现低功耗实时语义分割实验
- 研究轻量级编码器-解码器架构与注意力模块设计
- 用 perf.py 在自有硬件上剖析分割模型的延迟与算力指标

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Efficient Real-Time Semantic Segmentation Model for Low-Power GPU-Embedded Systems**
> L23: Real-time semantic segmentation for autonomous driving and robotics requires balancing pixel-level accuracy against
> L27: JetSeg (modules/model.py) pairs a lightweight encoder (**JetNet**) with an adapted **RegSeg** decoder and introduce

## 星数曲线

```mermaid
xychart-beta
    title "mmontielpz/jetseg 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-25 26 → 2026-12-24 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `91d11404b3b0` · [字段定义](../../DATASET.md)*
