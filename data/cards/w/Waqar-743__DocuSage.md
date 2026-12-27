# Waqar-743/DocuSage

⭐ 10 · TypeScript · 推送 2026-12-25 · [GitHub](https://github.com/Waqar-743/DocuSage) · [官网](https://waqar-743.github.io/DocuSage/) · 个人维护

**本地文档问答桌面应用：离线模型或云端 AI 查询自己的文件**

基于 Tauri v2 + React 19 + Rust 的 Windows 桌面应用，用户拖入 PDF、Markdown、TXT、CSV 等文件后用自然语言提问，回答附带可查证的引用段落（Sources 面板）。推理路径两条：内置 llama.cpp worker 运行 GGUF 模型实现本地离线推理；或配置 Gemini、OpenAI、Anthropic、Ollama、OpenRouter 及自定义 OpenAI 兼容端点的外部服务。检索端使用 SQLite FTS5 关键词搜索（语义包已禁用），外发请求前展示完整请求内容供用户审查，密钥存于 OS keyring。也可从源码构建于 Linux/macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 llama.cpp worker 运行 GGUF 模型的本地推理
- 供应商配置档支持 Gemini/OpenAI/Anthropic/Ollama/LM Studio/OpenRouter 与自定义端点
- 外发前完整请求审查（Privacy Boundary）与严格离线模式
- 跨文件段落搜索、双文件对比、2–4 模型并排比较

## 适用场景

- 在不上传文件的前提下向本地文档提问并获得带出处的回答
- 离线环境下用 GGUF 模型做私有文档问答
- 在多个模型间并排对比同一文档问题的回答
- 严格离线模式下屏蔽所有网络请求使用聊天功能

## 场景标签

`聊天机器人` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L31: 3. **Ask your files:** Drop a file into the window, or click **Add files**, and start asking questions! Press `Alt+
> L52: - **Provider profiles** support Gemini, OpenAI, Anthropic, Ollama, LM Studio, OpenRouter and custom OpenAI-compatib
> L53: - **Local passage search:** Drag and drop PDFs, Markdown, TXT, CSV, JSON, HTML, and source code (up to 50 MB). Smal

## 星数曲线

```mermaid
xychart-beta
    title "Waqar-743/DocuSage 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-26 10 → 2026-12-27 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `85b6c87ea870` · [字段定义](../../DATASET.md)*
