# jiru-labs/proofkey

⭐ 12 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/jiru-labs/proofkey) · [官网](https://chromewebstore.google.com/detail/loibjoemoahkajjnfioajcibcamhdafc) · 组织维护

**Chrome 写作助手扩展：语法纠错走你自选的 LLM 与 API key**

面向 Chrome/Edge 的开源写作助手扩展，交互形式为行内下划线、建议卡片与快捷改写动作，引擎可指向用户自己的 LLM 端点：自带 36 个 provider 预设，覆盖三种远程传输协议与本地/设备内模型，支持备份 provider 故障切换、逐动作自定义提示词与快捷键。无后端、无账号、无遥测。Google Docs 因 canvas 渲染不支持；兼容性表区分 Verified/Untested/Not supported。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 36 个 provider 预设：chat_completions / openai_responses / anthropic_messages 三种远程传输，加 chrome_builtin 与 in_browser 两种设备内传输
- 支持 Chrome 内置 Gemini Nano 与本地 Ollama/llama.cpp，文本不出本机
- 9 种右键快捷动作与可编辑提示词，逐动作独立快捷键
- 备份 provider：主 provider 失败时自动尝试备用并告知哪一方失败

## 适用场景

- 在 Gmail/Outlook 等网页邮箱里用自己配置的模型做语法检查与改写
- 用本地模型处理文字，文本不离开本机
- 为不同改写动作设置各自的快捷键与提示词

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L11: A Grammarly-style writing assistant for Chrome that talks to **your** LLM, using **your** API key — or, in Google C
> L67: - **36 provider presets** over three remote transports (`chat_completions`, `openai_responses`, `anthropic_messages

## 星数曲线

```mermaid
xychart-beta
    title "jiru-labs/proofkey 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-25", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-09 10 → 2027-01-02 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `97283623ca5b` · [字段定义](../../DATASET.md)*
