# noir4y/comment-translate.nvim

⭐ 20 · Lua · MIT · 推送 2026-12-27 · [GitHub](https://github.com/noir4y/comment-translate.nvim) · 个人维护

**Neovim 插件：用在线/本地 LLM 翻译代码注释与字符串**

一个 Neovim 插件，用 Tree-sitter 识别注释与字符串，将其翻译后在浮动窗口显示、内联展示或替换 Visual 选区。翻译后端支持 Google、OpenAI、Anthropic、Gemini 等远程服务，也支持本地 Ollama 离线运行；请求通过 curl 标准输入传递，缓存仅存内存。要求 Neovim 0.10+、plenary.nvim 与 curl；默认 setup 启用 Google 与自动 hover，README 提示隐私影响并建议从关闭自动 hover 开始。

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

- hover 弹窗、内联切换、Visual 选区替换三种翻译方式
- 支持本地 Ollama 离线翻译（默认端点 localhost:11434）
- Tree-sitter 精确定位注释/字符串，正则作回退
- curl 经标准输入传文本与 API key，翻译缓存仅内存保存

## 适用场景

- 阅读带外文注释的代码时悬浮查看中文翻译
- 在隐私敏感场景用本地 Ollama 离线翻译注释
- 将选中的外文字符串直接替换为目标语言

## 场景标签

 · 领域:开发者工具/编辑器插件

## 证据(README 行号)

> L6: Translate a comment or string in a Neovim popup, read comments alongside your
> L18: - For local translation, use Ollama with its default endpoint.
> L36: - Neovim 0.10 or later, plenary.nvim, and `curl`

## 星数曲线

```mermaid
xychart-beta
    title "noir4y/comment-translate.nvim 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-15", "2026-12-29"]
    y-axis "stars" 19 --> 22
    line [21, 20, 20]
```

2026-11-30 21 → 2026-12-29 20（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `bce930f54c0a` · [字段定义](../../DATASET.md)*
