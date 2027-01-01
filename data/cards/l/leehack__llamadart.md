# leehack/llamadart

⭐ 100 · Dart · MIT · 推送 2026-12-31 · [GitHub](https://github.com/leehack/llamadart) · [官网](https://llamadart.leehack.com) · 个人维护

**给 Flutter/Dart 开发者的设备端 LLM 推理库**

llamadart 是一个 Dart/Flutter 库，通过统一 API 在用户设备上运行 LLM：GGUF 模型路由到 llama.cpp，.litertlm 包路由到 LiteRT-LM，覆盖 Android、iOS、macOS、Linux、Windows 与 Web（实验性）。提示词保留在设备本地，无推理服务器、无 API key，模型下载后原生端无需联网。功能含流式生成、多轮会话、结构化输出、工具调用、多模态输入、语音转录、图像生成与嵌入检索。Web 支持为实验性，不支持的平台组合抛出异常。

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

- 统一 API：GGUF 走 llama.cpp、.litertlm 走 LiteRT-LM，按平台自动路由
- 设备端推理：无推理服务器与 API key，原生端模型下载后可离线
- 支持结构化输出、工具调用、嵌入/RAG、语音转录与图像生成
- 构建钩子下载预编译原生运行时，无需 C++ 工具链

## 适用场景

- 在 Flutter 应用中集成离线设备端对话与文本生成
- 构建本地多模态应用（图像/音频/视频输入、OCR、语音转录）
- 为移动端 RAG 应用生成嵌入向量与重排序
- 在浏览器中通过 WebGPU 运行 GGUF 模型的实验性场景

## 场景标签

`推理引擎` `RAG` `多模态` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L9: **Run LLMs on the user's device from Flutter and Dart, with one API.**
> L16:  Your Flutter or Dart app calls one llamadart API. llamadart routes GGUF models to llama.cpp and .litertlm bundles 
> L67: Requires Dart SDK `>=3.10.7`. Flutter apps need Flutter `>=3.38.6`, iOS `16.4`

## 星数曲线

```mermaid
xychart-beta
    title "leehack/llamadart 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-24", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 92 --> 101
    line [93, 94, 95, 97, 98, 99, 100, 100]
```

2026-12-03 93 → 2027-01-01 100（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4a4b900fbdc6` · [字段定义](../../DATASET.md)*
