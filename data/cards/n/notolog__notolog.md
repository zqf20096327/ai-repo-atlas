# notolog/notolog

⭐ 34 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/notolog/notolog) · [官网](https://notolog.app) · 个人维护

**面向写作者的本地优先 Markdown 编辑器，带 AI 助手**

基于 Python 与 PySide6 构建的开源 Markdown 编辑器，本地优先、注重隐私。编辑器功能包括实时语法高亮、实时预览、自适应行号与代码块；内置 AI 助手，可在云端 OpenAI 兼容端点与本地推理后端之间选择。可选模块提供本地文本转语音朗读与文件加密（PBKDF2HMAC+Fernet）。支持 19 种界面语言、6 种主题，跨 Windows/macOS/Linux 运行；Python 3.11–3.14，编辑器最低 4 GB 内存，本地模型另需内存。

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

- AI 助手支持三种后端：OpenAI API、ONNX Runtime GenAI（本地）、llama.cpp（本地 GGUF）
- 本地文本转语音：NeMo-Speech.cpp 与 MagpieTTS，含播放/暂停/停止控制
- 可选文件加密（PBKDF2HMAC + Fernet AES-128 CBC），无遥测或跟踪
- 19 种语言界面、6 种内置主题、跨平台

## 适用场景

- 本地编辑 Markdown 并在编辑器内调用 AI 协助写作
- 无网络环境下使用本地 LLM 与本地 TTS 朗读文档
- 需要加密保存笔记文件的场景

## 场景标签

`AI 助手` `语音合成` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L12: Notolog is an open-source Markdown editor built with Python and PySide6, featuring AI-powered assistance and local-
> L56: - **AI Assistant** - Supports: OpenAI API, ONNX Runtime GenAI (local), and llama.cpp (local, GGUF models)

## 星数曲线

```mermaid
xychart-beta
    title "notolog/notolog 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 31 --> 35
    line [32, 33, 34, 34]
```

2026-12-03 32 → 2027-01-02 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6de15d9ee428` · [字段定义](../../DATASET.md)*
