# Kronbii/thermal-super-resolution

⭐ 10 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Kronbii/thermal-super-resolution) · [官网](https://ramikronbi.com/projects/thermal-super-resolution) · 个人维护

**为无人机与地面机器人提供单通道热成像实时超分辨率**

将 RGB 超分网络 IMDN 改造为单通道输入，从 RGB 预训练权重迁移并用热成像专用损失（关注梯度、对比度与结构）重训，训练数据为 FLIR ADAS v2 加自建热数据。提供 ×2/×3/×4 尺度，×2 达 34.2 dB PSNR；部署侧使用 FP16/INT8 并以多线程流水线（采集、预处理、推理、显示）计时测量吞吐。仓库含对比视频生成与流式吞吐脚本；训练 checkpoint 未提交，需自备模型文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- IMDN 单通道改造 + RGB 预训练权重迁移 + 热成像专用损失重训
- ×2 达 34.2 dB PSNR / 0.840 SSIM，提供 ×2–×4 三档尺度
- FP16/INT8 多线程推理流水线，逐阶段计时
- 在 Jetson Orin（机载无人机）20–30 FPS，RTX 3070 笔记本 GPU ~130 FPS（×2）

## 适用场景

- 给低成本低分辨率热像仪的输出做实时增强
- 在机载 Jetson 上为下游检测器提供更清晰的热成像帧
- 生成低分辨率与超分结果的并排对比视频

## 场景标签

`图像视频处理` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L16: The catch is that an RGB-trained model has learned the statistics of photographs. It is rewarded for inventing text
> L28: |RTX 3070 laptop GPU|~130 FPS at ×2, ~60 FPS at ×4|
> L49: 1. **Adapt.** The IMDN layers go from three RGB channels to one thermal channel (`IMDN(in_nc=1, out_nc=1)`), to mat

## 星数曲线

```mermaid
xychart-beta
    title "Kronbii/thermal-super-resolution 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-20"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-16 10 → 2026-12-20 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `6ccbcacae315` · [字段定义](../../DATASET.md)*
