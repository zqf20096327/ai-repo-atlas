# stoerr/chatGPTtools

⭐ 27 · JavaScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/stoerr/chatGPTtools) · [官网](https://chatgpttools.stoerr.net/) · 个人维护

**面向命令行的 OpenAI ChatGPT API 生产力工具集**

个人业余开发的工具集合，包含多个围绕 OpenAI chat completion API 的命令行脚本、书签小程序和网页应用。主脚本 chatgpt 从命令行访问 ChatGPT chat completion API，其余脚本基于它实现 OCR 转 markdown、DALL-E 3 图像生成、语音听写、嵌入生成、文件摘要、URL 摘要、token 计数、音频转录等功能。脚本也可通过 -api 参数接入 OpenAI 兼容 API（LM Studio、ollama、Google Gemini、Anthropic Claude）。网页部分部署在 GitHub 站点，README 未给出安装命令，作者声明无担保。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- chatgpt 主脚本从命令行访问 chat completion API 并管理会话
- 约 30 个脚本覆盖 OCR、图像生成、语音听写/转录、摘要、嵌入、token 统计等
- 支持通过 -api 参数接入 OpenAI 兼容 API（LM Studio、ollama、Gemini、Claude）
- 包含网页摘要、页面样式提取书签小程序和听写应用

## 适用场景

- 在命令行中提交 prompt 并管理对话获取模型输出
- 将扫描的 A4 图片转换为 markdown、音频文件转录为文本
- 对网页或本地文件做摘要并提问
- 用 DALL-E 3 从文本提示生成图片

## 场景标签

`图像生成` `OCR` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L58: There is a couple of scripts in bin/ which you might like. The main script is `chatgpt` (a `chatgptcompletion`
> L59: symlink also works), which allows to access the ChatGPT chat completion API from the command line in various ways;
> L98: Since the main `chatgpt` script uses the OpenAI API and many LLM applications / providers provide a compatible API,

## 星数曲线

```mermaid
xychart-beta
    title "stoerr/chatGPTtools 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-25 27 → 2026-12-24 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `609b1ef23ecc` · [字段定义](../../DATASET.md)*
