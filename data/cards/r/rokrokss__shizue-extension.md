# rokrokss/shizue-extension

⭐ 28 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/rokrokss/shizue-extension) · [官网](https://shizue.net) · 个人维护

**Chrome 侧边栏 AI 助手扩展：聊天、摘要与双语翻译**

以 Chrome 侧边栏形式将 LLM 集成到浏览流程的开源扩展（MIT）。功能包括：AI 聊天侧栏（可附加页面/标签页/PDF/Office/EPUB 文件并显示答案出处）、网页双语对照翻译、划词工具栏（翻译/改写/语法修正/起草回复）、YouTube/Twitch/Netflix 等平台的字幕翻译、浏览器自动操作（每步确认、不触碰密码字段）、页面摘要、图片 OCR 与漫画气泡翻译、备忘录。支持登录 ChatGPT 套餐使用或自带 API key，数据仅存于浏览器本地，无自有服务器。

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

- 支持登录 ChatGPT 套餐使用，无需 API key；也支持自带 OpenAI/Gemini/Anthropic/OpenRouter key
- 本地模型路径：可接 Ollama、LM Studio、llama.cpp，无需 API key
- YouTube/Twitch/Netflix 等平台双语字幕，Twitch 默认走 Chrome 本地翻译不上传内容
- 浏览器自动操作带逐步确认与危险动作拦截，CAPTCHA 留给用户

## 适用场景

- 阅读外文网页时获得双语对照翻译
- 在侧边栏对当前页面提问、总结与检索历史浏览
- 观看带字幕视频时显示母语双语字幕
- 让 AI 代理代为填写表单等页面操作

## 场景标签

`AI 助手` `浏览器自动化` `OCR` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L16: Shizue is a Chrome extension designed for integrating Large Language Models (LLMs) into the daily Browse workflow. 
> L96: ### 🤖 Multiple AI Model Support:

## 星数曲线

```mermaid
xychart-beta
    title "rokrokss/shizue-extension 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-10", "2026-12-21", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 22 --> 29
    line [23, 24, 25, 26, 27, 28, 28]
```

2026-12-02 23 → 2026-12-31 28（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `94e2816b2cc8` · [字段定义](../../DATASET.md)*
