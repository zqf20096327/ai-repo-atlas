# TusharKanjariya/gopu

⭐ 5 · Rust · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/TusharKanjariya/gopu) · [官网](https://gopu.tusharkanjariya.me/) · 个人维护

**Windows 本地优先桌面助手：按键读写屏幕记忆并润色文本**

基于 Rust/Tauri 的 Windows 桌面应用：通过 Windows 辅助功能 API（非截屏）读取屏幕文本，写入本地可搜索记忆；在任意文本框按一个键即可由模型起草回复、润色草稿、执行指令或改写选区。支持多语言上下文提醒与按日运行的保存式询问，答案附来源链接。无账号、无后台分析，模型调用仅在用户触发时发生；0.2.5 为英文界面，0.x 期间设置与记忆格式可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 任意文本框按键触发：起草/润色/执行指令/改写选区
- 经 Windows accessibility 读取屏幕文本入本地记忆，答案带来源链接
- 支持接入 Groq、OpenAI、Anthropic、OpenRouter、Ollama
- 隐私机制：密码/银行/一次性验证码页面不读取，敏感数字保存前掩码

## 适用场景

- 在邮件、聊天、浏览器中按键让 AI 润色或起草文字
- 向本地记忆提问'今天做了什么/还有什么没完成'
- 把记忆以只读方式开放给 Claude Code、Cursor 等 MCP 客户端

## 场景标签

`AI 助手` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L25: Gopu reads on-screen text through Windows accessibility (never screenshots) into a local, searchable memory. Tap th
> L38: - **Bring any model**: Groq's free tier, OpenAI, Anthropic, OpenRouter, or Ollama on your own PC.

## 星数曲线

```mermaid
xychart-beta
    title "TusharKanjariya/gopu 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-16 3 → 2026-12-22 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `c97ab9ea0808` · [字段定义](../../DATASET.md)*
