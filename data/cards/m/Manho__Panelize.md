# Manho/Panelize

⭐ 95 · JavaScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Manho/Panelize) · [官网](https://panelize.dev) · 个人维护 · 中文 README

**浏览器扩展：一次向多家 AI 发同一提问并排比较回答**

开源的 Chrome/Edge 扩展：用户输入一次提示词，同时发送到 ChatGPT、Claude、Gemini、Grok、DeepSeek、Kimi、Qwen、豆包、智谱等内置 AI 网站，各回答在 22 种可选布局的面板中并排展示。内置面板加载各服务商真实网站并复用用户已有登录，无需 API key；另可添加自定义 AI 网站（Perplexity、Poe 等）或 OpenAI 兼容 API（Ollama、OpenRouter 等）。附带提示词库、比较结果导出 PNG、隐私模式，数据存于本地浏览器存储。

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

- 一次输入同时发送多家 AI，并排比较回答
- 22 种可拖拽布局（1×2 至 2×12）
- 支持自定义 AI 网站与 OpenAI 兼容 API 混合面板
- 比较结果可导出为图片，数据本地存储不上传

## 适用场景

- 同时向多个 AI 聊天机器人问同一问题并比较答案
- 用已有账号登录、不申请 API key 也能比较多模型
- 把本地 Ollama 与云端 AI 网站放在同一窗口对比

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L28: Panelize is a free, open-source Chrome and Edge extension that sends one prompt to ChatGPT, Claude, Gemini, Grok, D
> L42: Type your question once and send it to ChatGPT, Claude, Gemini, Grok, Doubao, DeepSeek, Kimi, Qwen, Zhipu (China), 
> L54: - **OpenAI-Compatible APIs:** Connect local servers (`Ollama` works out of the box with zero CORS setup, `LM Studio

## 星数曲线

```mermaid
xychart-beta
    title "Manho/Panelize 星数(近 18 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 73 --> 97
    line [75, 77, 78, 79, 80, 79, 81, 82, 83, 85, 86, 88, 89, 90, 91, 93, 95, 95]
```

2026-11-17 75 → 2026-12-16 95（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `6726e01cbfa8` · [字段定义](../../DATASET.md)*
