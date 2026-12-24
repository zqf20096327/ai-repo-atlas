# ShadowLoveElysia/AiNiee-Next

⭐ 270 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/ShadowLoveElysia/AiNiee-Next) · 个人维护 · 中文 README

**面向译者与本地化者的 LLM 批量翻译工具**

基于大语言模型的批量翻译工具，覆盖小说、电子书、文档、字幕、游戏文本与实时音视频字幕，提供桌面 GUI、WebUI、CLI/TUI 多种交互方式。通过 API 模式接入 OpenAI 兼容接口、Anthropic、Google、DeepSeek 及本地模型接口，支持术语表注入、角色召回、翻译记忆、断点续传与补译校验；漫画翻译以独立扩展形式提供本地识别、清字嵌字与 CBZ 导出；支持 MCP Server 与 Skills 供外部 AI 客户端接入。依赖 Python 3.12 与 uv。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持文本、EPUB、DOCX/PPTX、字幕、Ren'Py/Translator++ 等多格式批量翻译
- 术语/禁翻词按需注入、角色召回、翻译记忆与剧情摘要记忆等一致性机制
- 漫画翻译扩展：本地 OCR、清字嵌字、HighRes 版面检测、CBZ 导出
- MCP Server（stdio/streamable-http/SSE）与 Skills HTTP/CLI 服务

## 适用场景

- 批量翻译小说和 EPUB 电子书并保持译名一致
- 给游戏文本做本地化并回写工程文件
- 漫画嵌字翻译与对照原图校对
- 直播或视频的实时/离线字幕翻译

## 场景标签

 · 领域:翻译与本地化工具

## 证据(README 行号)

> L5: AiNiee-Next 是一个基于大语言模型的批量翻译工具，支持小说、电子书、文档、字幕、游戏文本以及实时音视频字幕的处理。
> L74:  - **API 模式（最常用）**：在接口管理里选择平台（支持 OpenAI 兼容接口、Anthropic、Google、DeepSeek 以及 Sakura / LocalLLM 等本地模型接口），填写接口地址、API Key
> L188: - **MCP / Skills / Docker**：支持启动 MCP Server（stdio / streamable-http / SSE）与 Skills HTTP/CLI 服务，可将翻译推理交给外部 AI 客户端，由

## 星数曲线

```mermaid
xychart-beta
    title "ShadowLoveElysia/AiNiee-Next 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 253 --> 271
    line [254, 255, 256, 257, 258, 259, 260, 261, 263, 265, 266, 268, 270]
```

2026-11-25 254 → 2026-12-24 270（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `4b4d5a5a589f` · [字段定义](../../DATASET.md)*
