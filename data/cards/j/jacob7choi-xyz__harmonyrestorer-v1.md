# jacob7choi-xyz/harmonyrestorer-v1

⭐ 18 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/jacob7choi-xyz/harmonyrestorer-v1) · [官网](https://harmonyrestorer.online/) · 个人维护

**修复模拟时代古典录音的降噪 Web 应用（OpGAN）**

面向模拟时代古典录音的修复应用，处理磁带嘶声、黑胶爆音、电源嗡声与高频损失：上传音频后由后端运行自训练的 1D Operational GAN（OpGAN，基于 Ince et al. 2022）输出 16 kHz 单声道修复结果。后端 FastAPI + PyTorch，前端 React/TypeScript；模型在合成退化数据上训练和基准测试，README 明确尚未在真实模拟转录上测试。部署为单个 AWS Lambda 函数，托管版限 4 MB/10 分钟且一次只能处理一个任务；也可用 Docker Compose 本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自训练 1D OpGAN，16 kHz 单声道推理，可切换 UVR-DeNoise 引擎（DENOISER_ENGINE=uvr）
- 支持 WAV/MP3/FLAC/OGG/M4A/AAC 输入，五种格式输出
- 数据集流水线：145 首公有领域古典录音，146,200 训练对，支持 CUDA 混合精度训练
- API 一体化处理（POST /api/v1/denoise），上传含魔数字节校验、限速与字节预算等控制

## 适用场景

- 去除古典录音中的磁带嘶声和黑胶爆音
- 自托管对录音文件做 16 kHz 单声道降噪
- 在合成退化数据上训练和评测音频修复模型

## 场景标签

 · 领域:音频处理/音频修复

## 证据(README 行号)

> L3: A web app built to restore analog-era classical recordings (tape hiss, vinyl crackle, hum, high-frequency loss). It 
> L5: - **Model**: a custom-trained OpGAN, based on Ince et al. 2022. UVR-DeNoise, through audio-separator, can be selecte
> L7: - **Stack**: FastAPI and PyTorch on the backend, React and TypeScript on the frontend.

## 星数曲线

```mermaid
xychart-beta
    title "jacob7choi-xyz/harmonyrestorer-v1 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-24 18 → 2026-12-23 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `2c2ee5bc179c` · [字段定义](../../DATASET.md)*
