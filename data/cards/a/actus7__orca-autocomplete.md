# actus7/orca-autocomplete

⭐ 3 · TypeScript · MIT · 推送 2026-11-12 · [GitHub](https://github.com/actus7/orca-autocomplete) · 个人维护

**为 Orca IDE 提供内联 AI 代码补全（灰字建议）的插件**

Orca IDE 的插件，在用户输入时以灰色文字显示 AI 生成的代码建议，Tab 接受、Esc 取消；内置 Monaco 编辑器，AI 关闭时仍提供语言服务器错误与补全、片段、postfix 模板和联动重命名。通过 OpenAI、Anthropic、OpenRouter、Mistral/Codestral、Ollama 或任意 OpenAI/Anthropic 兼容端点获取补全，Ollama 与 Mistral 走 fill-in-the-middle 方式。限制：需 Orca 1.4.257+，语言服务器仅覆盖本地工作区文件。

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

- 内联灰字补全，支持整段/逐词/逐行接受（Tab、Ctrl+→、Ctrl+Alt+→）
- 支持 OpenAI/Anthropic/OpenRouter/Mistral/Ollama 及任意兼容 API 端点
- 内置 Monaco 编辑器与多语言语言服务器集成（离线补全、错误、跳转、重命名）
- 面板提供建议接受率与响应耗时统计，数据仅存本机

## 适用场景

- 在 Orca IDE 里输入代码时获得 AI 内联补全
- 用本地 Ollama 模型做免费、私密的代码补全
- AI 关闭时仍用语言服务器、片段和 postfix 模板写代码
- 对比不同模型的补全接受率与延迟后选型

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: Gray suggestions as you type, from the AI provider you choose. Press **Tab** to accept one, **Esc** to dismiss it. A
> L7: Works with **OpenAI**, **Anthropic**, **OpenRouter**, **Mistral / Codestral**, **Ollama** (free, on your computer) a
> L12: orca plugin install actus7/orca-autocomplete

## 星数曲线

```mermaid
xychart-beta
    title "actus7/orca-autocomplete 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-09"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-09 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `7d5be0e9a6ac` · [字段定义](../../DATASET.md)*
