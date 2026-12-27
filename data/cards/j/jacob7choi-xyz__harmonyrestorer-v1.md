# jacob7choi-xyz/harmonyrestorer-v1

⭐ 18 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/jacob7choi-xyz/harmonyrestorer-v1) · [官网](https://harmonyrestorer.online/) · 个人维护

**修复模拟时代古典录音噪声的去噪 Web 应用**

上传录音后由后端运行一个从零训练的 1D Operational GAN（OpGAN，基于 Ince et al. 2022），输出去除磁带嘶声、黑胶碎裂声、电源哼声与高频损失的 16 kHz 单声道音频；可通过 audio-separator 改选 UVR-DeNoise 引擎。后端 FastAPI + PyTorch，前端 React/TypeScript；托管端部署为单个 AWS Lambda 函数（并发 1，一次只处理一个任务），上传上限 4 MB/10 分钟，结果保留 20 分钟；模型在合成噪声上训练与评测，尚未在真实模拟转录上测试。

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

- 从零训练的 1D OpGAN 去噪模型，16 kHz 单声道输出
- 支持 DENOISER_ENGINE=uvr 切换 UVR-DeNoise 引擎
- 支持 WAV/MP3/FLAC/OGG/M4A/AAC 输入与多种格式输出
- 数据集管线从公有领域古典录音构建训练对（146,200 对）

## 适用场景

- 修复有磁带嘶声或黑胶碎裂声的旧古典录音
- 通过 API 将音频文件提交去噪并下载结果
- 本地 Docker 部署运行自己的去噪服务

## 场景标签

 · 领域:音频处理/机器学习

## 证据(README 行号)

> L3: A web app built to restore analog-era classical recordings (tape hiss, vinyl crackle, hum, high-frequency loss). It 
> L7: - **Stack**: FastAPI and PyTorch on the backend, React and TypeScript on the frontend.

## 星数曲线

```mermaid
xychart-beta
    title "jacob7choi-xyz/harmonyrestorer-v1 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-28 18 → 2026-12-27 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c05a2fd7726a` · [字段定义](../../DATASET.md)*
