# leehack/llamadart

⭐ 94 · Dart · MIT · 推送 2026-12-06 · [GitHub](https://github.com/leehack/llamadart) · [官网](https://llamadart.leehack.com) · 个人维护

**Dart/Flutter 端侧 LLM 推理包：统一 API 跑 GGUF 与 LiteRT-LM**

一个 Dart 包，通过 llama.cpp 运行 GGUF 模型、通过 LiteRT-LM 运行 .litertlm 捆绑包，覆盖 Android/iOS/macOS/Linux/Windows/Web 六端，对外暴露同一 Dart API。功能包括流式生成、结构化 JSON 输出、工具调用、嵌入与重排、多模态输入、语音转写与文生图（原生平台预览）、运行时 LoRA 适配器。Web 支持为实验性，依赖 WebGPU 桥接与 COOP/COEP 头。模型加载到设备后原生推理无需网络。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Dart API 封装 llama.cpp（GGUF）与 LiteRT-LM（.litertlm）两套运行时
- 流式聊天、结构化 JSON 输出、基于聊天模板的工具调用
- 嵌入/重排、多模态输入、语音转写、文生图（原生平台，预览）
- 五种引擎实现共享的能力检查接口，按模型文件类型自动路由后端

## 适用场景

- 在 Flutter 应用中离线运行本地大模型
- 为跨平台应用添加端侧语音识别与文本生成
- 在浏览器中通过 WebGPU 桥接加载 GGUF 模型

## 场景标签

`推理引擎` `语音识别` `图像生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L7: `llamadart` is a Dart package for on-device inference. It runs GGUF models
> L60: All five engine types implement `LlamadartEngine<C extends EngineCapabilities>`

## 星数曲线

```mermaid
xychart-beta
    title "leehack/llamadart 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-27", "2026-12-05", "2026-12-07"]
    y-axis "stars" 77 --> 95
    line [78, 88, 91, 92, 93, 94, 94]
```

2026-11-07 78 → 2026-12-07 94（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `77d276a1a618` · [字段定义](../../DATASET.md)*
