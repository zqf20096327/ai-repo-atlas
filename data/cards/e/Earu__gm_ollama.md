# Earu/gm_ollama

⭐ 10 · Rust · MIT · 推送 2026-12-03 · [GitHub](https://github.com/Earu/gm_ollama) · 个人维护

**为 Garry's Mod 提供 Ollama 本地 LLM 的 Lua 绑定模块**

一个 Garry's Mod 二进制模块，为 Ollama API 提供 Lua 绑定，使 GMod 服务器/客户端脚本能调用本地运行的 LLM。异步 API 覆盖文本生成、带上下文的对话、流式输出、结构化 JSON 输出、图像输入、tool calling、嵌入生成，以及模型列表/信息/可用性/内存中模型等管理接口；配置项包括服务器 URL 与请求超时。所有回调采用错误优先模式。构建需 Rust 工具链，产物为按 GMod 命名规则放置的 DLL，仅支持 Windows/Linux；不提供预编译安装包，需自行编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Generate/Chat/Embeddings 等完整 Ollama API 的异步 Lua 绑定
- 支持流式输出、JSON schema 结构化输出与 tool calling
- 支持 base64 图像输入（vision 模型）与 thinking 开关/等级
- 模型管理接口：列表、详情、可用性检查、运行中模型

## 适用场景

- 在 GMod 服务器里给玩家做 !ai 聊天指令的 AI 助手
- 在 GMod Lua 脚本中生成文本或嵌入向量
- 为 GMod 角色接本地模型的对话系统

## 场景标签

 · 领域:游戏/LLM 集成

## 证据(README 行号)

> L3: A Garry's Mod binary module that provides Lua bindings for the Ollama API, allowing you to connect to local LLMs dir
> L83: #### `Ollama.Generate(model, prompt, system, callback, options)`
> L111: #### `Ollama.Chat(model, messages, callback, options)`

## 星数曲线

```mermaid
xychart-beta
    title "Earu/gm_ollama 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-15"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-13 10 → 2026-12-15 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `b66b3ef8ec7e` · [字段定义](../../DATASET.md)*
