# dreamlessx/LandmarkDiff-public

⭐ 10 · Python · MIT · 推送 2026-05-01 · [GitHub](https://github.com/dreamlessx/LandmarkDiff-public) · [官网](https://huggingface.co/spaces/dreamlessx/LandmarkDiff) · 个人维护

**从单张照片预测面部整形术后效果的开源扩散模型工具**

以解剖条件化潜在扩散为核心的术后效果预测系统：输入一张 2D 临床照片或手机自拍，先提取 MediaPipe 478 点面部网格，按术式施加基于人体测量数据标定的高斯 RBF 形变，将线框经 ControlNet 条件化的 Stable Diffusion 1.5 合成术后人脸，再用拉普拉斯金字塔融合与 CodeFormer/Real-ESRGAN 后处理，并以 ArcFace 校验身份一致性。支持 6 种术式、4 种推理模式、5 类临床边缘情况标志，并按 Fitzpatrick 肤色分层报告指标。TPS 模式可在纯 CPU 运行；另提供 Gradio 演示、SLURM 训练脚本与 Docker/Apptainer 镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 种术式预设与 0-100% 强度调节
- 4 种推理模式（TPS CPU / img2img / ControlNet / ControlNet+IP-Adapter）
- Fitzpatrick I-VI 分层公平性评估与临床边缘情况标志
- Gradio 5 页签 Web 演示与 Docker/Apptainer 容器

## 适用场景

- 术前向患者展示术后的可视化预览以管理预期
- 在无 3D 扫描设备的诊所用手机照片做模拟
- 研究者在按肤色分层的指标上评估面部生成公平性

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L17: Photorealistic facial surgery outcome prediction from a single photo, powered by anatomically-conditioned latent di
> L33: LandmarkDiff extracts MediaPipe's 478-point face mesh from the input photo, applies procedure-specific Gaussian RBF
> L26: - **4 inference modes:** TPS (CPU), img2img, ControlNet, ControlNet+IP

## 星数曲线

```mermaid
xychart-beta
    title "dreamlessx/LandmarkDiff-public 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-23 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `3f95c7788f70` · [字段定义](../../DATASET.md)*
