# yeahhe365/Gemini-Nexus

⭐ 1,138 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/yeahhe365/Gemini-Nexus) · 个人维护 · 中文 README

**Chrome 侧边栏 AI 助手扩展：多模型接入与浏览器控制**

运行在 Chrome 侧边栏或独立标签页的 AI 助手浏览器扩展。用户可选择模型后对当前页面提问、选中文字引用、截屏翻译、读取 PDF，经 Gemini Web 或多家 API 服务获取回答。关键机制包括：Gemini Web 通过最小化窗口复用网页会话（无需 API key）、九类 API 提供商驱动、基于 Chrome DevTools Protocol 的浏览器控制工具循环（导航/交互/观察/脚本执行）、以及通过 SSE/HTTP/WebSocket 连接外部 MCP 服务器扩展工具。README 说明使用未公开接口可能违反 Google 服务条款，风险由用户承担。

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

- 九种模型接入方式：Gemini Web（免 API key）、Gemini API、OpenAI 兼容/官方、DeepSeek、OpenRouter、Qwen/DashScope、Anthropic、Zhipu
- 基于 Chrome DevTools Protocol 的 agentic 浏览器控制：页面导航、表单填写、快照观察、脚本执行
- 支持通过 SSE、streamable HTTP、WebSocket 连接外部 MCP 服务器并纳入工具循环
- 上下文摘要压缩与近期轮次裁剪，限制超出模型上下文的风险

## 适用场景

- 在侧边栏中对当前网页提问、翻译截图或读取 PDF
- 让 AI 通过工具循环代为执行浏览器操作任务
- 用一个扩展切换多家模型服务并管理 API key
- 连接本地 MCP 代理为对话扩展自定义工具

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a2d0c23c55f3` · [字段定义](../../DATASET.md)*
