# omollohzack/AI

⭐ 16 · CSS · 推送 2026-11-25 · [GitHub](https://github.com/omollohzack/AI) · 个人维护

**开发者用的自然语言生成代码片段 Web 助手**

Python Flask 应用：接收自然语言提示，通过 OpenAI 兼容的 chat-completions API 生成代码片段，在 GitHub 风格聊天界面中以可复制代码块展示。内置 NVIDIA/OpenAI/OpenRouter 预设并支持自定义兼容端点，保留原终端界面。带注册登录与 Google/Apple/GitHub OAuth 社交登录，模型 API key 与登录凭据分离。原生 Anthropic 与 Gemini API 格式不受支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言提示生成代码片段，网页聊天界面展示
- 支持 NVIDIA/OpenAI/OpenRouter 及自定义 OpenAI 兼容端点
- 保留原终端命令行界面
- Google/Apple/GitHub OAuth 社交登录

## 适用场景

- 本地搭建一个对话式代码片段生成工具
- 通过配置兼容端点接入自己可用的模型服务
- 作为 OpenAI API 的入门实验项目参考

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: A small Python web app that generates code snippets from natural-language prompts using configurable OpenAI-compatib
> L8: - Sends prompts to an OpenAI-compatible chat-completions API
> L10: - Supports NVIDIA, OpenAI, OpenRouter, and custom compatible endpoints

## 星数曲线

```mermaid
xychart-beta
    title "omollohzack/AI 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-11"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-04 16 → 2026-12-11 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `bb1b495d0c3b` · [字段定义](../../DATASET.md)*
