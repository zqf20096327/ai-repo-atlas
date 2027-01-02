# YeyingLab/nighttime_dehaze

⭐ 185 · Python · 推送 2026-12-22 · [GitHub](https://github.com/YeyingLab/nighttime_dehaze) · [官网](https://arxiv.org/abs/2308.01738) · 组织维护 · 中文 README

**夜间雾图增强模型：供研究者去除雾、光晕并还原可见度**

ACM MM 2023 论文《Enhancing Visibility in Nighttime Haze Images Using Guided APSF and Gradient Adaptive Convolution》的官方实现仓库，作者来自 Yeying Jin 等人。提供 5 个预训练检查点（dehaze/GTA5/NHR/NHM/NHC.pt），配套 RealNightHaze、GTA5 夜间雾等数据集（Dropbox/百度网盘下载），通过 main_test.py 在真实与合成数据上推理，并附 PSNR/SSIM 评测脚本。另含 Matlab 编写的 APSF 光晕渲染与可视化代码；Edge 部分给出 PyTorch 1.9 + CUDA 10.1 环境配置。许可为学术及非商业用途的 MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 5 个预训练检查点与百度网盘/Dropbox 下载通道
- 附 RealNightHaze、GTA5 夜间雾等数据集及合成雾-干净图对
- 提供 PSNR/SSIM 评测脚本与结果可视化页面
- 含 Matlab 版 APSF 夜间光晕渲染代码

## 适用场景

- 在真实夜间雾图上运行去雾模型生成可见度增强结果
- 在 GTA5/NHR/NHM/NHC 合成数据上复现论文指标
- 用 APSF 代码合成带光晕的夜间图像对做训练数据

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L4: > Enhancing Visibility in Nighttime Haze Images Using Guided APSF and Gradient Adaptive Convolution\
> L50: CUDA_VISIBLE_DEVICES=1 python main_test.py --dataset dehaze --datasetpath /diskc/yeying/night_dehaze/dataset/Intern
> L77: ## APSF-Guided Nighttime Glow Rendering

## 星数曲线

```mermaid
xychart-beta
    title "YeyingLab/nighttime_dehaze 星数(近 3 点)"
    x-axis ["2026-12-23", "2027-01-01", "2027-01-02"]
    y-axis "stars" 184 --> 187
    line [186, 185, 185]
```

2026-12-23 186 → 2027-01-02 185（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `90bf49934bb8` · [字段定义](../../DATASET.md)*
