# xenith-ai/xenith

⭐ 28 · JavaScript · 推送 2026-11-26 · [GitHub](https://github.com/xenith-ai/xenith) · [官网](https://xenith.ai) · 组织维护

**浏览器内全客户端运行的本地隐私语音助手**

基于 WebAssembly 在浏览器中完全客户端运行的 LLM 语音助手：包含自定义唤醒词检测、语音识别、文本转语音与 LLM 对话，所有推理均在浏览器内完成，数据不离开设备，可离线使用并支持灵活更换模型。要求设备配备独立 GPU 且浏览器支持 WebGPU。项目致谢部分表明其依赖 Whisper（语音识别）、Silero VAD（语音检测）、VITS（语音合成）与 WebLLM（浏览器内 LLM 引擎）等开源成果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 语音助手完全在浏览器客户端运行，无需数据上传
- 支持自定义唤醒词检测与可选择的合成语音
- 推理全程本地，支持离线使用
- 支持灵活更换模型

## 适用场景

- 在浏览器中使用无需联网的语音助手
- 对语音对话数据隐私有本地化要求
- 无后端服务器场景下的语音交互原型

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L7: Powered by Web Assembly, Xenith enables fully client-side execution of LLM-based voice assistants with custom wake-w
> L15: - **Dedicated GPU** - This runs AI models directly on your machine via WebAssembly, meaning you'll need a GPU or it

## 星数曲线

```mermaid
xychart-beta
    title "xenith-ai/xenith 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-26 28 → 2026-12-25 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b477be469583` · [字段定义](../../DATASET.md)*
