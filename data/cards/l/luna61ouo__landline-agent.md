# luna61ouo/landline-agent

⭐ 36 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/luna61ouo/landline-agent) · 个人维护 · 中文 README

**让 AI 通过自家固话打用户审批过的电话**

基于 landline-hub 构建的代理服务：你的 AI 或脚本通过 requester API 提交电话简报，Gemini Live 语音模型以台湾腔中文完成通话，返回逐字稿与录音。核心机制是人工审批票据：白名单外号码需经 Discord 按钮或自建前端批准后才拨出；简报批准后锁定（bind_brief），语音模型在通话中无检索能力，只可挂断、等待、按分机键。仅支持台湾号码格式，依赖 Gemini API key 与 landline-hub。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- requester/agent/approver 三方分离的令牌与凭证安全设计
- 白名单外来电需人工审批票据，简报批准后哈希锁定
- 每通电话留下黑盒记录：提示词、时间线、双声道录音与逐字稿
- 噪声门跟随背景噪声，容忍嘈杂店面环境

## 适用场景

- 让 AI 代打餐厅订位电话并留下逐字稿
- 查询商店营业时间或库存
- 以 Discord 按钮审批 AI 发起的通话请求

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **Let an AI make phone calls for you through your own landline – and you press the button that lets it dial.**
> L11: Book a table, ask about opening hours, check whether a shop has something in stock. Your AI (or any script) hands o
> L13: It runs on top of landline-hub, which owns the phone line. Voice model: Gemini Live.

## 星数曲线

```mermaid
xychart-beta
    title "luna61ouo/landline-agent 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-12-09 36 → 2026-12-11 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `ab0ebe47c742` · [字段定义](../../DATASET.md)*
