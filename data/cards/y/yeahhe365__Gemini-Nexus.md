# yeahhe365/Gemini-Nexus

⭐ 1,138 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/yeahhe365/Gemini-Nexus) · 个人维护 · 中文 README

**Chrome 侧边栏 AI 助手扩展，集成 Gemini Web/API 与多提供商接口**

面向 Chrome 用户的浏览器 AI 助手扩展（Manifest V3，侧边栏/独立标签页运行）：可对当前页面提问、引用选中文本、截图翻译、处理图像与 PDF。支持多种接入方式——Gemini Web（免 API key，通过后台标签页操作网页）、Gemini API、OpenAI 兼容/官方、DeepSeek、OpenRouter、Qwen/DashScope、Anthropic、Zhipu，每个提供商有专属驱动与端点配置。内置基于 Chrome DevTools Protocol 的浏览器控制工具循环（导航/交互/观察/脚本执行），可通过 SSE、streamable HTTP、WebSocket 连接外部 MCP 服务器。README 提示 Gemini Web 集成与水印去除功能可能违反 Google 服务条款，使用风险由用户承担。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多提供商切换：Gemini Web/API、OpenAI、DeepSeek、OpenRouter、Qwen、Anthropic、Zhipu，各带专属驱动
- 基于 Chrome DevTools Protocol 的 agentic 浏览器控制工具循环（navigate/click/fill/evaluate_script 等）
- 外部 MCP 服务器接入（SSE/streamable HTTP/WebSocket），多服务器工具路由
- 页面问答、选中文本引用、截图与图像处理、PDF 读取，支持临时聊天与上下文压缩

## 适用场景

- 在侧边栏对当前网页内容提问或翻译截图
- 让 AI 通过工具循环代为操作浏览器页面
- 用一套扩展界面切换多家模型 API 服务
- 将外部 MCP 服务器工具接入浏览器对话

## 场景标签

`浏览器自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L15: Open Gemini Nexus in Chrome’s side panel or in a separate tab. Choose a model, then select text on a page, capture 
> L37: - Switch among **Gemini Web**, **Gemini API**, **OpenAI Compatible API**, **OpenAI Official API**, **DeepSeek API**
> L91: Built on `background/control/` and Chrome DevTools Protocol, Gemini Nexus lets AI perform agentic browser tasks thr

## 星数曲线

```mermaid
xychart-beta
    title "yeahhe365/Gemini-Nexus 星数(近 14 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-27"]
    y-axis "stars" 1128 --> 1139
    line [1131, 1129, 1130, 1129, 1130, 1129, 1130, 1135, 1136, 1137, 1138, 1137, 1138, 1138]
```

2026-11-28 1,131 → 2026-12-27 1,138（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `bbef02dc9de1` · [字段定义](../../DATASET.md)*
