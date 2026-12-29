# milanglacier/minuet-ai.nvim

⭐ 1,488 · Lua · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/milanglacier/minuet-ai.nvim) · 个人维护

**Neovim 插件：接入多家 LLM 提供边打字边出现的代码补全**

面向 Neovim 用户的 LLM 代码补全插件，提供双模式：面向 chat 类 LLM 的专门提示词补全，以及面向 DeepSeek、Codestral、Qwen 等模型的 FIM 补全。支持五种前端（virtual-text、nvim-cmp、blink-cmp、built-in、mini.completion），可作 in-process LSP 服务器运行；流式输出、逐行接受多行建议、输入同步以减少请求。要求 Neovim 0.10+ 和至少一家提供商的 API key，本地模型可经 Ollama 或 llama-server 接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双模式补全：chat LLM 专门提示词 + FIM（DeepSeek/Codestral/Qwen 等）
- 五种前端：virtual-text、nvim-cmp、blink-cmp、built-in、mini.completion
- 可作 in-process LSP 服务器提供补全与 inline completion
- 实验性的 next-edit prediction（Minuet duet）命令

## 适用场景

- 在 Neovim 中获得边输入边出现的 LLM 代码补全
- 用 Ollama 或 llama.cpp 本地模型做离线补全
- 在 nvim-cmp/blink-cmp 中把 LLM 补全作为一个 source 接入

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L12: - AI-powered code completion with dual modes:
> L16: - Support for multiple AI providers (OpenAI, Claude, Gemini, Codestral, Ollama,
> L50: # Requirements

## 星数曲线

```mermaid
xychart-beta
    title "milanglacier/minuet-ai.nvim 星数(近 19 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 1464 --> 1491
    line [1466, 1467, 1468, 1469, 1470, 1472, 1474, 1475, 1478, 1481, 1482, 1484, 1483, 1485, 1486, 1488, 1489, 1488, 1488]
```

2026-11-30 1,466 → 2026-12-29 1,488（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `e786f0bcdf48` · [字段定义](../../DATASET.md)*
