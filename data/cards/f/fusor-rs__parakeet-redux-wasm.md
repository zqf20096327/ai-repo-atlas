# fusor-rs/parakeet-redux-wasm

⭐ 3 · JavaScript · MIT · 推送 2026-11-12 · [GitHub](https://github.com/fusor-rs/parakeet-redux-wasm) · [官网](https://huggingface.co/spaces/fusorlabs/parakeet-redux-wasm) · 组织维护

**浏览器 CPU 端语音转文字 Web 应用：本地转录无需服务器**

将 Moondream Parakeet Redux（NVIDIA parakeet-tdt-0.6b-v3 的 1.58-bit 版本，支持 25 种欧洲语言）编译为 WebAssembly，在浏览器标签页内对音频做语音转文字。模型 199 MB 一次性下载并缓存，转录全程零网络请求，无 GPU、无 API key。提供浏览器页面（实时听写、文件转录）、原生 CLI 与基准工具，实时性指标与字错误率随运行实时测量。项目处于 v0.1 实验阶段，完整听写功能目前仅测试于 Chrome/Edge。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 浏览器 CPU 上运行，116 秒音频 3 秒转录（M4 Pro 八线程）
- 模型一次下载后离线运行，转录期间零网络请求
- 三值权重 T2b128 格式存储，SIMD 解包计算
- 提供无浏览器的原生 CLI 转录 16 kHz WAV

## 适用场景

- 在浏览器里实时把说的话转成文字
- 离线转录本地录音文件且音频不出设备
- 用 CLI 批量转写 WAV 音频

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L11: Speak, or pick a recording, and read what was said, transcribed by Moondream Parakeet Redux, a 1.58-bit version of 
> L13: parakeet-redux-wasm is the app around the model: a fusor page, the browser runtime and a native CLI. The model itse


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c32881a60630` · [字段定义](../../DATASET.md)*
