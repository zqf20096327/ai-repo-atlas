# miaotouy/aio-hub

⭐ 146 · TypeScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/miaotouy/aio-hub) · [官网](http://aiohub-app.com) · 个人维护 · 中文 README

**本地优先的桌面 AI 工作站：对话工作区+开发日常工具集**

基于 Tauri + Vue 3 + TypeScript 构建的跨平台桌面应用，核心是高度模块化的 LLM 对话工作空间：统一上下文管道（正则清洗、注入组装、RAG、世界书、Token 限制）、上下文分析器、74 个宏、兼容 SillyTavern 正则与角色卡。同时提供 OCR、网页蒸馏、窗口自动化、Git 管理、FFmpeg 媒体处理等人类工作台工具，工具注册表中标记 agentCallable 的方法供 Agent 在审批边界内调用，并可通过 VCP 协议作分布式节点互操作。提供 Windows/macOS/Linux 安装包，源码构建需 Bun/Rust 工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一上下文管道与上下文分析器，可视化查看发送给 LLM 的原始请求
- 兼容 SillyTavern 角色（V2/V3）、世界书、正则与快捷动作
- Agent Skills 渐进式披露与沙箱脚本执行（Bun/Node/Python）
- VCP 双向互操作：本地能力注册为分布式节点、远端工具桥接

## 适用场景

- 管理和深度调试复杂的 LLM 对话上下文与角色扮演会话
- 本机批量 OCR、字幕提取、视频转码等日常文件处理
- 在授权审批边界内让 Agent 调用本地工具
- 与 SillyTavern 生态的角色卡和世界书资产互通

## 场景标签

`OCR` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6:  本地优先的 AI 能力枢纽 | 人类工作台与 Agent 运行时
> L76: - **广泛适配**: 原生支持 OpenAI, Anthropic, Gemini, xAI (Grok), SiliconFlow, DeepSeek, Vertex AI 等，兼容 Ollama 等本地模型。
> L103: 工具注册表同时承载工具页、内部服务和 Agent 方法。只有显式标记为 `agentCallable` 的方法才会进入模型可发现目录；调用还会经过参数规范化、审批策略、异步任务管理和结果回注。这样，人可以直接接管高复杂度工作台，

## 星数曲线

```mermaid
xychart-beta
    title "miaotouy/aio-hub 星数(近 5 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-26", "2026-12-03", "2026-12-04"]
    y-axis "stars" 143 --> 147
    line [145, 144, 145, 146, 146]
```

2026-11-01 145 → 2026-12-04 146（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9b3d774a89d7` · [字段定义](../../DATASET.md)*
