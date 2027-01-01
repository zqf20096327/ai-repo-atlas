# chefnero2999/OmniLLM

⭐ 4 · Kotlin · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/chefnero2999/OmniLLM) · [官网](https://github.com/chefnero2999/OmniLLM/releases/latest) · 个人维护

**Android 零账号 AI 工作台：本地 GGUF 离线推理+免密钥云端路由**

面向 Android 用户的隐私优先 AI 客户端，以 Kotlin/Jetpack Compose 构建、Material 3 界面。核心机制有二：一是通过 llama.cpp 在设备端运行 GGUF 模型，可配置线程、GPU 层数、flash attention 与 Q8 KV cache；二是免密钥云路由，内置健康探测与限流退避，并提供 BYOK 插槽。功能覆盖语音对话、思维导图、Slash 工作流、HTML/SVG 沙盒预览、离线 RAG 文档库、模型对比 Arena 及系统级全局唤起。提供签名 APK 与源码构建（需 JDK 17、Android SDK 35），支持 Android 9.0+，无账号、遥测与强制 API key，支持一键严格离线模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- llama.cpp 设备端 GGUF 推理，可配置线程/GPU 层/flash attention
- 免密钥云路由：健康探测、限流退避、可选 BYOK（Groq/Gemini/OpenRouter）
- 离线 RAG：本地导入 pdf/txt/md/json，分块检索并给出引用
- HTML/SVG 沙盒实时预览与 Mini-Apps 离线复用

## 适用场景

- 在手机上完全离线运行本地大模型对话
- 导入个人文档建立离线检索问答知识库
- 免注册免密钥直接使用多个云端模型
- 在任何应用中划词调用解释/摘要/翻译/改写

## 场景标签

`RAG` `推理引擎` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L4: Run local GGUF models 100% offline with `llama.cpp` or route seamlessly across keyless cloud models — no sign-up, no
> L16: - **100% Offline Local Inference**: Download or import `.gguf` models directly in **Vault** and run them on-device 
> L17: - **Zero-Key Cloud Routing**: Built-in keyless cloud routing with live provider health probes, automatic rate-limit

## 星数曲线

```mermaid
xychart-beta
    title "chefnero2999/OmniLLM 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `116b96804f1d` · [字段定义](../../DATASET.md)*
