# noir4y/comment-translate.nvim

⭐ 20 · Lua · MIT · 推送 2026-12-24 · [GitHub](https://github.com/noir4y/comment-translate.nvim) · 个人维护

**Neovim 插件：用在线或本地 LLM 翻译代码注释与字符串**

运行在 Neovim（0.10+）中的翻译插件，通过 Tree-sitter 识别光标处注释与字符串，支持悬浮弹窗翻译、整缓冲区行内注释翻译（沉浸模式）以及用译文替换 Visual 选区。翻译服务可配置为 Google、OpenAI、Anthropic、Gemini 或本地 Ollama（默认端点 localhost:11434，无需 API key），通过 curl 经标准输入传文本与密钥，缓存仅存内存。依赖 plenary.nvim 与 curl，默认 setup 开启自动悬浮并使用 Google，安装示例默认关闭自动悬浮。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 悬浮弹窗、行内沉浸模式、Visual 选区替换三种翻译方式
- 支持本地 Ollama 离线翻译与 OpenAI/Anthropic/Gemini 托管服务
- Tree-sitter 精确识别翻译目标，正则回退并说明局限
- 翻译文本与 API key 经 stdin 传给 curl，缓存仅存内存

## 适用场景

- 阅读代码时在弹窗中查看外文注释的翻译
- 开启沉浸模式让整个缓冲区的注释显示译文
- 选中一段字符串后用译文直接替换
- 离线环境下用本地 Ollama 翻译代码注释

## 场景标签

 · 领域:开发者工具/编辑器插件

## 证据(README 行号)

> L6: Translate a comment or string in a Neovim popup, read comments alongside your
> L17: - Google, OpenAI, Anthropic, and Gemini receive text remotely.
> L94: Tree-sitter identifies translation targets. Where the plugin falls back to

## 星数曲线

```mermaid
xychart-beta
    title "noir4y/comment-translate.nvim 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-15", "2026-12-25"]
    y-axis "stars" 19 --> 22
    line [21, 20, 20]
```

2026-11-26 21 → 2026-12-25 20（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a57d778f039b` · [字段定义](../../DATASET.md)*
