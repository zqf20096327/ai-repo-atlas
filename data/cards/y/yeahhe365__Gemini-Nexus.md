# yeahhe365/Gemini-Nexus

⭐ 1,137 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/yeahhe365/Gemini-Nexus) · 个人维护 · 中文 README

**Chrome 侧栏 AI 助手扩展：网页问答、截图处理与浏览器控制**

以 Chrome 扩展形式在侧面板或独立标签页提供对话界面，用户可选择模型后对当前页面提问、引用选中文本、分析截图或附带文件。支持多条接入通道：Gemini Web（免 API key，经后台标签页读写网页）、Gemini API 及 OpenAI 兼容/官方、DeepSeek、OpenRouter、Qwen/DashScope、Anthropic、Zhipu 等接口。内置基于 Chrome DevTools Protocol 的浏览器控制工具循环（导航、点击、填表、脚本执行），并可经 SSE/HTTP/WebSocket 连接外部 MCP 服务器。README 提示经未公开接口调用 Gemini Web 可能违反 Google 服务条款，由用户自担风险。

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

- 支持 Gemini Web 免 key 通道与 8 类 API 通道切换，含各自驱动适配
- 基于 Chrome DevTools Protocol 的 agentic 浏览器控制（导航/交互/观察/脚本）
- 通过 SSE、streamable HTTP、WebSocket 连接外部 MCP 工具服务器
- 上下文摘要压缩与近期轮次裁剪以控制上下文长度

## 适用场景

- 在 Chrome 侧栏针对当前网页提问或引用选中文本
- 截图翻译与图像分析
- 让 AI 通过工具循环执行浏览器自动化任务
- 接入自有 API key 在多家模型服务间切换

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: Open Gemini Nexus in Chrome’s side panel or in a separate tab. Choose a model, then select text on a page, capture 
> L37: - Switch among **Gemini Web**, **Gemini API**, **OpenAI Compatible API**, **OpenAI Official API**, **DeepSeek API**
> L91: Built on `background/control/` and Chrome DevTools Protocol, Gemini Nexus lets AI perform agentic browser tasks thr

## 星数曲线

```mermaid
xychart-beta
    title "yeahhe365/Gemini-Nexus 星数(近 15 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17"]
    y-axis "stars" 1128 --> 1138
    line [1129, 1130, 1129, 1130, 1131, 1129, 1130, 1129, 1130, 1129, 1130, 1135, 1136, 1137, 1137]
```

2026-11-18 1,129 → 2026-12-17 1,137（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `61a6c604aa00` · [字段定义](../../DATASET.md)*
