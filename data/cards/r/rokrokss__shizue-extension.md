# rokrokss/shizue-extension

⭐ 27 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/rokrokss/shizue-extension) · [官网](https://shizue.net) · 个人维护

**浏览器侧栏 AI 助手：页面摘要、双语翻译、YouTube 双语字幕**

开源的 Chrome 侧栏扩展，将 LLM 集成进日常浏览流程：提供 AI 聊天侧栏、网页双语对照翻译、选中文本工具栏、YouTube/Twitch/Netflix 等平台的双语字幕、浏览器自动化控制、页面摘要与 OCR 等。接入方式为 BYOK：可登录 ChatGPT 使用订阅额度、填入各家 API key、使用 OpenRouter，或连接本地模型。无自建服务器，密钥与聊天记录仅存浏览器本地；从 Chrome Web Store 安装，源码以 MIT 许可开放。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Sign in with ChatGPT 可直接使用订阅额度，无需 API key
- 支持 OpenAI/Gemini/Claude/DeepSeek/OpenRouter 及 Ollama、LM Studio、llama.cpp 本地模型
- YouTube、Twitch、Netflix 等平台的双语字幕，Twitch 默认走 Chrome 内置翻译不上传
- 浏览器控制可逐步点击、填写表单，敏感操作前弹出确认

## 适用场景

- 阅读外文网页时对照双语翻译辅助理解
- 看 YouTube/Netflix 视频时显示原语与译语双行字幕
- 在侧栏直接向 LLM 提问、总结当前页面
- 选中文本即时翻译、改写语气或润色语法

## 场景标签

`AI 助手` `浏览器自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L16: Shizue is a Chrome extension designed for integrating Large Language Models (LLMs) into the daily Browse workflow. 
> L18: Shizue provides a free, open-source alternative to commercial services (e.g., Sider) that **restricts access to new

## 星数曲线

```mermaid
xychart-beta
    title "rokrokss/shizue-extension 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-04", "2026-12-10", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 21 --> 28
    line [22, 23, 24, 25, 26, 27, 27]
```

2026-11-26 22 → 2026-12-25 27（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d9aa55ebdc59` · [字段定义](../../DATASET.md)*
