# sonsuzdongu/qutai

⭐ 4 · TypeScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/sonsuzdongu/qutai) · [官网](https://qutai.sonsuzdongu.com) · 个人维护

**面向手机用户的代理型 AI 浏览器：代填表、购物、预订与调研**

基于 Expo 的开源移动浏览器（Android/iPhone，Apple silicon 的 iPad/Mac），内嵌可读取并操作页面的 agent 助手，支持填表、购物、预订、调研，每个关键动作前询问用户。数据存储在本机（expo-sqlite），AI 请求从手机直连用户选择的 provider；可用自有 API key（Anthropic/OpenAI/Gemini/OpenRouter/自托管 OpenAI 兼容服务）或 Qutai Credits。提供"发送给 AI 的内容"审计日志、任务级费用估算、加密备份与书签导入导出。pro 版支持账号云端备份。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 助手在标签页内读取并操作页面，关键动作前经用户确认
- 请求直达 provider，本地存储与隐私模式不落盘
- "What was sent to the AI" 列出每次请求的内容明细与留存策略
- 基于 provider 用量与价格表的近似费用估算（含缓存与搜索分解）

## 适用场景

- 在手机上让 AI 代为比较商品、填写表单、预订服务
- 用自有 API key 接入 Claude/GPT/Gemini 控制成本
- 需要查看每次 AI 请求实际发送了哪些页面内容的用户

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Qutai is an open-source agentic AI browser for Android and iPhone** (also iPad and Mac with Apple silicon). Its
> L13: An AI-powered mobile browser for iOS and Android: an agent that can read and use the page for you,

## 星数曲线

```mermaid
xychart-beta
    title "sonsuzdongu/qutai 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `f28984ad9a99` · [字段定义](../../DATASET.md)*
