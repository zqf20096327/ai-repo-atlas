# yohasebe/openai-chat-api-workflow

⭐ 319 · Ruby · MIT · 推送 2026-12-30 · [GitHub](https://github.com/yohasebe/openai-chat-api-workflow) · 个人维护

**Mac 用户通过 Alfred 调用 OpenAI 模型完成问答、图像与语音任务**

面向 Alfred 5/6（Powerpack 版）用户的 macOS 工作流：在 Alfred 中输入 gpt + 问题即可调用 OpenAI API，答案在本地启动的浏览器 Web UI 中继续对话。支持四种查询模式、文件附件（PDF/Office/表格/代码等）、屏幕截图问答、图像生成与编辑、语音输入、音频文件转录和文本朗读。模型、推理力度、记忆跨度、TTS 语音等均在设置中配置；API key 可存入 1Password 或 Keychain。需要 Alfred Powerpack 与 OpenAI API key，终端录音需 SoX。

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

- Alfred 关键词/通用操作/快捷键三种方式调用 OpenAI 查询
- 本地 Web UI 支持对话、联网搜索、聊天内生成与编辑图像
- 文件问答支持 PNG/PDF/Word/Excel/PowerPoint 等格式，单请求最大 50 MB
- 语音输入、音频转录（最多 25 MB）与文本转语音朗读

## 适用场景

- 在任意应用中选中文本后快捷键调用 OpenAI 问答或翻译
- 截图后直接向模型询问屏幕上的内容
- 把音频文件快速转录为文本并复制到剪贴板
- 用自然语言描述生成或修改图像

## 场景标签

`聊天机器人` `图像生成` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L3: 🎩 An Alfred workflow for using OpenAI's models. Ask a question in Alfred, or send text selected in another app, and 
> L18: 4. Open Alfred, type `gpt what is a large language model?` and press Return. The answer opens in your browser, and 
> L50: - `Web search` lets the model search the web and link to its sources. It is on by default

## 星数曲线

```mermaid
xychart-beta
    title "yohasebe/openai-chat-api-workflow 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-14", "2026-12-24", "2026-12-27", "2026-12-31"]
    y-axis "stars" 317 --> 321
    line [318, 319, 320, 319, 319]
```

2026-12-02 318 → 2026-12-31 319（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f15ef0d1d3ea` · [字段定义](../../DATASET.md)*
