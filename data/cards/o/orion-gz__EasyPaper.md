# orion-gz/EasyPaper

⭐ 42 · JavaScript · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/orion-gz/EasyPaper) · 个人维护

**给研究者/读者提供 PDF 的 AI 翻译、阅读、批注与对话工作区**

面向论文与一般文档的网页/桌面工作区：提供原文与 AI 译文并排的句级对齐阅读、基于文档上下文的 AI 问答与摘要、高亮批注与含批注的 PDF 导出。研究模式针对论文做结构、方法与引用分析；Lab Mode 支持多账户共享服务器、SSH 连接推理服务器。以 Tauri 桌面应用（Windows/macOS/Linux）与自托管 Web（Docker）两种形式提供，桌面版内置后端 sidecar，无需另装 Python/Node.js。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原文与 AI 译文并排的句级对齐阅读器
- 支持本地 Ollama、Gemini、Claude、OpenAI 及 CLI 类 AI Provider（Antigravity/Claude Code/Codex）
- 桌面应用（msi/dmg/AppImage/deb/rpm）与自托管 Web/Docker 部署
- 写作辅助：在文献库中检索依据、校验草稿引用

## 适用场景

- 上传论文后生成 AI 翻译并做阅读前简报
- 向文档库提问并跳转到依据页面
- 实验室内部署共享文档与模型的服务器

## 场景标签

`科研工具` `文档问答` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L11: EasyPaper는 PDF를 AI로 번역하고, 읽고, 주석을 남기고, 문서 내용을 바탕으로 대화할 수 있는 웹·데스크톱 워크스페이스입니다. 로컬 Ollama, Gemini, Claude, OpenAI와 An
> L34: - 원문과 AI 번역문을 나란히 보는 문장 단위 정렬 뷰어
> L40: - Windows, macOS, Linux용 네이티브 데스크톱 앱 및 자체 호스팅 웹 앱

## 星数曲线

```mermaid
xychart-beta
    title "orion-gz/EasyPaper 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-23"]
    y-axis "stars" 41 --> 44
    line [43, 42, 42]
```

2026-11-24 43 → 2026-12-23 42（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `9e7abe52e2f6` · [字段定义](../../DATASET.md)*
