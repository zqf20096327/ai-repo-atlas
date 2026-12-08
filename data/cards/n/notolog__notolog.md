# notolog/notolog

⭐ 32 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/notolog/notolog) · [官网](https://notolog.app) · 个人维护

**带本地 AI 助手与语音朗读的 Markdown 编辑器**

基于 Python 与 PySide6 的开源 Markdown 编辑器，提供编辑模式实时语法高亮、实时预览、行号与代码块支持。AI 部分提供三种后端：OpenAI 兼容 API、ONNX Runtime GenAI 本地推理（如 Phi-3、Llama）、llama.cpp 本地 GGUF 模型推理（如 Llama、Mistral、Qwen）。另含基于 NeMo-Speech.cpp 与 MagpieTTS 的本地文本转语音、可选文件加密（PBKDF2HMAC + Fernet）、19 种语言界面与 6 个内置主题。支持 Windows/macOS/Linux，编辑器本体最低 4 GB 内存，本地模型需额外内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种 AI 助手后端：OpenAI 兼容 API、ONNX Runtime GenAI、llama.cpp（GGUF）
- 本地文本转语音（NeMo-Speech.cpp + MagpieTTS），带播放/暂停/停止控制
- 可选文件加密（Fernet AES-128 CBC）与无遥测的本地推理选项
- 19 种语言界面与 6 个内置主题

## 适用场景

- 在本地隐私优先的环境下写 Markdown 并调用本地模型辅助写作
- 朗读文档或选中文本
- 需要加密保存笔记文件的场景

## 场景标签

`AI 助手` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L7: Notolog is an open-source Markdown editor built with Python and PySide6, featuring AI-powered assistance and local-f
> L51: - **AI Assistant** - Supports: OpenAI API, ONNX Runtime GenAI (local), and llama.cpp (local, GGUF models)
> L80: Notolog supports three AI backends:

## 星数曲线

```mermaid
xychart-beta
    title "notolog/notolog 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-08"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-28 31 → 2026-12-08 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `01c8dee4d0f4` · [字段定义](../../DATASET.md)*
