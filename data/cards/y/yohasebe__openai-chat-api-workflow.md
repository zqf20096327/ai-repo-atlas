# yohasebe/openai-chat-api-workflow

⭐ 319 · Ruby · MIT · 推送 2026-12-26 · [GitHub](https://github.com/yohasebe/openai-chat-api-workflow) · [官网](https://github.com/yohasebe/openai-text-completion-workflow) · 个人维护

**给 Alfred 5 用户的 OpenAI 聊天工作流**

一个 Alfred 5/6 工作流，让用户通过 Alfred 关键词或通用操作把问题、选中文本、文件、截图与语音发给 OpenAI 模型，答案在本地启动的浏览器 Web UI 中继续对话。支持四种提问模式、图像生成/编辑、网页搜索开关、音频文件转录与文本朗读。需要 Alfred Powerpack 与 OpenAI API key，API key 可存于 1Password 或 macOS 钥匙串；本地 Web UI 通过环回地址端口访问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 gpt/openai 关键词与 macOS 通用操作发送文本、文件、截图提问
- 本地浏览器 Web UI 支持对话、图像生成/编辑、网页搜索与语音输入
- 音频文件转录复制到剪贴板，并支持文本转语音朗读与语音选型
- API key 支持 1Password CLI 引用或 macOS 钥匙串存储

## 适用场景

- 在任意应用中选中文本一键发给 GPT 提问或翻译
- 用截图向模型询问屏幕上的内容
- 把音频文件快速转录并复制到剪贴板
- 在 Alfred 中直接生成图像并继续修改

## 场景标签

`聊天机器人` `图像生成` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L3: 🎩 An Alfred workflow for using OpenAI's models. Ask a question in Alfred, or send text selected in another app, and 
> L13: You need Alfred 5 or 6 with the Powerpack, and an OpenAI API key.
> L18: 4. Open Alfred, type `gpt what is a large language model?` and press Return. The answer opens in your browser, and 

## 星数曲线

```mermaid
xychart-beta
    title "yohasebe/openai-chat-api-workflow 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-14", "2026-12-24", "2026-12-27", "2026-12-29"]
    y-axis "stars" 317 --> 321
    line [318, 319, 320, 319, 319]
```

2026-11-30 318 → 2026-12-29 319（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d2e83ab0ace1` · [字段定义](../../DATASET.md)*
