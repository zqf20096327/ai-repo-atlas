# haplollc/Mirage

⭐ 23 · Swift · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/haplollc/Mirage) · 个人维护

**iOS/macOS 端侧扩散图像生成 Swift 引擎库**

面向 Swift 开发者的端侧推理库：以 Swift actor 封装 stable-diffusion.cpp 与 ggml-metal，在 Apple silicon 的 iOS/macOS 上直接加载 GGUF 扩散模型，无需转换为 Core ML。支持 Z-Image Turbo、ERNIE Image Turbo、Chroma1-HD 等 bundle（各自绑定特定文本编码器与 VAE），另暴露基于 Qwen3-TTS 的流式语音合成。安装需以递归子模块克隆并通过脚本获取或用 Xcode/CMake/Ninja 构建 xcframework。框架内置 arm64 二进制，模型权重需另行下载；LoRA、textual inversion、ControlNet 控制不在当前 Swift API 内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 封装 stable-diffusion.cpp + ggml-metal 的 Swift API，支持 iOS 17 / 模拟器 / macOS 14 的 arm64 切片
- 直接加载 GGUF 扩散模型，支持逐步预览（投影或轻量 tae 解码器）与任务取消
- 附流式 Qwen3-TTS 语音合成（24 kHz mono PCM）与 ESRGAN 放大
- 内置 Metal 兼容标志、内存预检（os_proc_available_memory）与符号隔离机制

## 适用场景

- 在 iOS/macOS 应用内离线生成图像而不上传用户提示词
- 按设备内存预算加载和释放多 GB 模型引擎
- 在 Apple silicon Mac 上复现并剖析生成基准
- 为应用接入流式端侧语音合成

## 场景标签

`图像生成` `语音合成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L2: Swift actors for on-device images, video and speech on iOS and Apple silicon Macs, backed by stable-diffusion.cpp, q
> L38: Clone as a local Swift package with recursive submodules. Run `./Scripts/fetch-xcframework.sh` before adding `.pack
> L182: - `stable-diffusion.cpp` - the engine doing all the actual work

## 星数曲线

```mermaid
xychart-beta
    title "haplollc/Mirage 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-21"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-22 22 → 2026-12-21 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e678a361b15a` · [字段定义](../../DATASET.md)*
