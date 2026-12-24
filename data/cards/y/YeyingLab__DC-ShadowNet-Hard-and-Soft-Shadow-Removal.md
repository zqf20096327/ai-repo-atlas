# YeyingLab/DC-ShadowNet-Hard-and-Soft-Shadow-Removal

⭐ 256 · Python · 推送 2026-12-22 · [GitHub](https://github.com/YeyingLab/DC-ShadowNet-Hard-and-Soft-Shadow-Removal) · [官网](https://arxiv.org/abs/2207.10434) · 个人维护 · 中文 README

**给研究者用的单图像硬/软阴影去除模型（ICCV 2021）**

ICCV 2021 论文 DC-ShadowNet 的官方代码库，从单张图像去除硬阴影与软阴影，采用无监督域分类器引导的网络，在 SRD、AISTD、ISTD、USR、LRSS 数据集上以非配对方式训练。仓库提供 PyTorch 环境配置、各数据集预训练模型（Dropbox/百度网盘）、单图测试与数据集测试脚本、训练命令（含色度损失与阴影鲁棒特征损失两个变体）以及 MATLAB 形式的 RMSE 评估脚本。许可证为 MIT，限学术与非商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 非配对训练的硬/软阴影去除网络，附 5 个数据集的预训练模型
- 提供单图测试、数据集测试与训练的完整命令
- 支持 Shadow-Free Chromaticity Loss 与 Shadow-Robust Feature Loss 两种训练变体
- MATLAB 脚本计算 RMSE 并复现论文表格

## 适用场景

- 去除照片中的硬阴影与软阴影
- 在 SRD/ISTD/AISTD/USR/LRSS 上复现论文实验结果
- 以无监督方式训练自己的阴影去除模型

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L4: > [DC-ShadowNet: Single-Image Hard and Soft Shadow Removal Using
> L27: conda install pytorch=1.10.2 torchvision torchaudio cudatoolkit=11.3 -c pytorch
> L57: ## Single Image Test

## 星数曲线

```mermaid
xychart-beta
    title "YeyingLab/DC-ShadowNet-Hard-and-Soft-Shadow-Removal 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 255 --> 257
    line [256, 256]
```

2026-12-23 256 → 2026-12-24 256（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `92c877af6e53` · [字段定义](../../DATASET.md)*
