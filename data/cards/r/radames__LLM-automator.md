# radames/LLM-automator

⭐ 154 · Python · 推送 2026-12-27 · [GitHub](https://github.com/radames/LLM-automator) · 个人维护

**macOS 系统服务：快捷键调 LLM 修正/改写选中文本**

一个 macOS Automator 工作流集合：在任意支持系统服务的应用中选中文本、按快捷键，即调用语言模型对文本进行修正、润色、缩短、翻译、摘要或执行自定义指令。安装脚本将服务写入 ~/Library/Services，密钥存入 macOS 钥匙串。支持 claude、openai、huggingface、ollama 四种接入方式，ollama 本地运行时文本不出本机；也可在 settings.toml 中添加任何 OpenAI 风格 API 的服务（如 LM Studio）。动作与界面文案通过 actions.toml/strings.toml 配置。仅面向 macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意应用内选中文本一键调用 LLM 修正/改写（macOS Services）
- 支持 claude/openai/huggingface/ollama 四种 provider，密钥存钥匙串
- actions.toml 可自定义提示词与动作，支持按动作指定 provider
- settings.toml 可接入任意 OpenAI 风格 API 服务

## 适用场景

- 在 Slack/邮件里选中文字按快捷键让它改写得更得体
- 选中文本一键翻译成英文或转成要点
- 用本地 Ollama 模型离线处理选中文本

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: Select text in any app that supports macOS Services, press a shortcut, and a language model fixes or rewrites it. Wo
> L20: ./install.sh claude    # or: openai, huggingface, ollama

## 星数曲线

```mermaid
xychart-beta
    title "radames/LLM-automator 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 153 --> 155
    line [154, 154]
```

2026-12-28 154 → 2026-12-31 154（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `49fce5639f25` · [字段定义](../../DATASET.md)*
