# ar-jan/llm-venice

⭐ 31 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/ar-jan/llm-venice) · 个人维护

**为 llm CLI 接入 Venice AI API 的插件**

LLM 工具的插件，通过 Venice AI API 提供聊天、结构化输出、图像/音频/视频附件输入、函数调用、服务端网页与 X 搜索、文本转语音、嵌入、图像生成/放大/编辑/背景移除，以及不调用模型的直接搜索、网页抓取与文档解析（PDF、DOCX 等）。通过 pip 或 llm install 安装，需配置 Venice API key，并可用 llm venice refresh 同步模型目录。面向使用 llm CLI 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 llm CLI 提供聊天、视觉/音频输入、函数调用与嵌入
- 支持文本转语音、图像生成、放大、编辑与背景移除
- 服务端 Web/X 搜索工具及不调用模型的搜索、抓取、文档解析命令
- 模型目录缓存于本地，可随 Venice 更新刷新

## 适用场景

- 在 llm CLI 中调用 Venice 托管的文本与多模态模型
- 命令行生成图像、语音或对图片做编辑与去背景
- 用嵌入命令对本地文件建索引并做相似检索

## 场景标签

`网页抓取` `图像生成` `文档解析` `语音合成` · 领域:效率与自动化

## 证据(README 行号)

> L8: LLM plugin for the Venice AI API — chat, vision, audio input, web & X search, image generation, upscaling, text-to-s
> L15: pip install llm-venice

## 星数曲线

```mermaid
xychart-beta
    title "ar-jan/llm-venice 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-23", "2026-12-24"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-25 30 → 2026-12-24 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b79917a4acf9` · [字段定义](../../DATASET.md)*
