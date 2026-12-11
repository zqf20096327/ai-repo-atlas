# carey-bk/LiveCopilot

⭐ 91 · Swift · MIT · 推送 2026-11-30 · [GitHub](https://github.com/carey-bk/LiveCopilot) · [官网](https://carey-bk.github.io/LiveCopilot/) · 个人维护 · 中文 README

**macOS 会议助手：实时转写、检索文档并流式给出建议回答**

面向访谈、会议与学术讨论的 macOS 原生应用（Swift/SwiftUI，DMG 分发，Universal，需 macOS 14+）：实时语音转写（本地 Zipformer/Paraformer/Apple 或 OpenAI Live）、从导入的 PDF/Markdown/TXT/DOCX 检索相关段落（内置 Arctic 嵌入模型，免下载）、在悬浮窗中流式输出回答建议与引用。用户自备各分析服务的 API key；Laya 触发模型（Apple Silicon）支持自动应答。无 OCR、无开发者中转服务器，密钥存于 Keychain。源码需 Xcode 与 XcodeGen 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时语音转写+本地文档检索+流式回答建议的悬浮窗工作流
- 内置 Arctic 检索模型与 Laya 自动触发模型，无需单独下载
- 支持多分析服务与本地 Ollama，隐私表格明示各阶段数据去向
- DMG 安装包经 Developer ID 签名与 Apple 公证，支持增量更新

## 适用场景

- 面试/会议中实时获得基于自己文档的回答建议
- 纯本地转写+检索、仅答案走云端 API 的低泄露组合
- 中英文界面下管理会议问答与引用历史

## 场景标签

`AI 助手` `语音识别` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L9: A native macOS assistant for interviews, meetings and academic discussions. LiveCopilot transcribes speech, retrieve
> L24: |AI answers|Your own API key for a supported analysis service|
> L44: 3. **Connect your analysis service.** Choose OpenAI, Claude, Gemini, DeepSeek, Qwen, GLM, Kimi, Doubao, SiliconFlow

## 星数曲线

```mermaid
xychart-beta
    title "carey-bk/LiveCopilot 星数(近 7 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-11-18", "2026-11-28", "2026-11-29", "2026-12-10", "2026-12-11"]
    y-axis "stars" 83 --> 92
    line [84, 86, 87, 88, 89, 91, 91]
```

2026-11-12 84 → 2026-12-11 91（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `1183b7d34518` · [字段定义](../../DATASET.md)*
