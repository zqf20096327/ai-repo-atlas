# noir4y/comment-translate.nvim

⭐ 20 · Lua · MIT · 推送 2026-12-23 · [GitHub](https://github.com/noir4y/comment-translate.nvim) · 个人维护

**在 Neovim 内用在线/本地 LLM 翻译代码注释与字符串**

一个 Neovim 插件，通过悬浮窗或沉浸式内联两种视图在编辑器内翻译注释与字符串，支持替换选中文本为译文。翻译后端可选经典翻译 API（如 Google）或 LLM（openai/anthropic/gemini/ollama），本地 Ollama 路径不将源文本发送到云端。使用 Tree-sitter 解析定位注释/字符串节点，解析失败时回退到正则；API key 经 stdin 传给 curl，缓存在内存中。要求 Neovim 0.10+、curl 与 plenary.nvim。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 悬浮翻译与沉浸式内联翻译两种模式
- LLM 后端支持 openai/anthropic/gemini/ollama，本地模型无需联网
- Tree-sitter 感知的注释/字符串检测，解析失败时正则回退
- API key 经 stdin 传递，缓存仅存内存

## 适用场景

- 阅读外语注释的开源代码时悬浮即译
- 用本地 Ollama 翻译敏感仓库代码且不外发文本
- 把选中的注释或字符串直接替换为译文

## 场景标签

 · 领域:开发者工具/编辑器插件

## 证据(README 行号)

> L6: Translate comments and strings directly in Neovim using hover or immersive inline views.
> L7: Supports classic translation APIs as well as LLM backends, including fully local models via Ollama.
> L21: - LLM translation support (`openai`, `anthropic`, `gemini`, `ollama`)

## 星数曲线

```mermaid
xychart-beta
    title "noir4y/comment-translate.nvim 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-15", "2026-12-24"]
    y-axis "stars" 19 --> 22
    line [21, 20, 20]
```

2026-11-25 21 → 2026-12-24 20（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `8c7890c9172a` · [字段定义](../../DATASET.md)*
