# chungpulsar/omega-pulsar

⭐ 4 · Shell · MIT · 推送 2027-01-01 · [GitHub](https://github.com/chungpulsar/omega-pulsar) · [官网](https://chungpulsar.com/omega-pulsar/) · 个人维护

**给 Linux 单卡用户的本地 AI 图像与视频/音频生成工作室**

以 Pure-Omega 编写的静态二进制工作室（约 1.6 MB），在 Linux x86-64 上直接读写 /dev/nvidia*、DRM 与 ALSA 设备，不依赖 Python/PyTorch/CUDA/Vulkan/ffmpeg。提供 Wayland 桌面 UI 与 DRM/KMS 直通 UI，核心 CLI 支持 FLUX.3 图像生成与 LTX-2.5 22B 视频+音频生成、img2img、inpainting、LoRA、REPL 与 agent/pipe 模式。模型权重需本地放置于 models/ 目录并经校验。范围限定单张 RTX 4090（sm_89），其他 GPU/系统未验证。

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

- 静态 ELF 直连 /dev/nvidia* 编译 SPIR-V 到 Ada Tensor-Core SASS
- 支持 FLUX.3 图像与 LTX-2.5 22B 视频+音频生成（本地 gguf/safetensors 权重）
- 100% 离线运行（零网络代码），Wayland UI 与零 socket DRM/KMS+ALSA UI 双栈
- 提供 --agent 键值输出与 --pipe IPC 协议供外部工具集成

## 适用场景

- 在 Linux + RTX 4090 上离线生成图像与带音频的短视频
- 通过 img2img/mask 做 2x 放大与 inpainting 编辑
- 用 --agent/--pipe 把生成能力接入自动化工作流
- 记录/回放工作台操作为 H.264+AAC mp4 演示视频

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: > **A local AI image & 22B video/audio studio in `1.6 MB` of static Pure-Omega binaries (`not a dynamic executable`)
> L60: |`bin/omega-flux3-worker`|`560 KB`|Direct `sm_89` FLUX.3 Image Klein (`Q8_0` DiT + Qwen3-VL-4B + FLUX.2 VAE) worker
> L81: ./omegapulsar --model flux3-klein --size 1024x576 "a red fox in snow"         # one-shot image

## 星数曲线

```mermaid
xychart-beta
    title "chungpulsar/omega-pulsar 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8a6dbfb86fda` · [字段定义](../../DATASET.md)*
