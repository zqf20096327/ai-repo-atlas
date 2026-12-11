# fusor-rs/voice-call-wasm

⭐ 3 · JavaScript · MIT · 推送 2026-11-12 · [GitHub](https://github.com/fusor-rs/voice-call-wasm) · [官网](https://huggingface.co/spaces/fusorlabs/voice-call-wasm) · 组织维护

**浏览器内全 CPU 语音通话：ASR+LLM+TTS 三模型协作**

在浏览器中运行的语音通话应用：三个模型（Moondream Parakeet Redux 做 ASR、Liquid AI LFM3-1.7B 做回复、Gradium Phonon 做英文 TTS）各自编译为独立的 WebAssembly 运行时并运行在独立 worker 中，页面负责串联与逐阶段计时。无需服务器、API key 与 GPU，模型加载后音频不出页面。当前为 v0.1 实验阶段，仅英文语音，通话为半双工、暂不支持打断；仅 Chrome/Edge 经端到端实测。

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

- ASR、LLM、TTS 三个模型分别编译为 WebAssembly 并在各自 worker 中运行
- 说话结束 1.5 秒后开始回复（含 0.6 秒静音判定），每轮延迟分六阶段计时
- 无服务器、无 API key、无 GPU，模型加载后零网络请求
- 三种线程/SIMD 构建按浏览器能力自动选择

## 适用场景

- 在浏览器中直接与语音助手对话而不上传音频
- 本地搭建 CPU 上的低延迟语音通话演示
- 在无 GPU 的设备上运行本地语音助手

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L11: Talk to the page and it talks back. This is **not a speech-to-speech model**: it is three models working together, 
> L13: voice-call-wasm is the app around the models: a fusor page that runs the call and times every turn. The models, com
> L75: - **Three models, three runtimes.** Each model is its own fusor-ai runtime in its own module worker, with its own t

## 星数曲线

```mermaid
xychart-beta
    title "fusor-rs/voice-call-wasm 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `5ddb1b913bee` · [字段定义](../../DATASET.md)*
