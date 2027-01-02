# 7XLabs/Aiva

⭐ 19 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/7XLabs/Aiva) · 组织维护

**给中小商户的开源 AI 电话/聊天接待员，预约点单**

基于 Next.js 的自托管 AI 接待员，覆盖电话、网页聊天、SMS 与 WhatsApp 四个入口。业务机制：按营业时间/假日/时区锁位防冲突的预约、菜单校验的点单、8 语言对话、人工转接、通话转写与摘要入库 dashboard；模型只决定说什么，工具层自行校验输入真实性。无 API key 也可试用（脚本化接待员），电话接入依赖 Twilio 账号，多租户与合规能力明确不支持。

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

- 预约/点单/改约取消/FAQ 解答/人工转接一体化接待流程
- 8 语言对话，自动跟随来电者切换语言
- 模型可替换：兼容 OpenAI chat 格式的任何 provider，含本地 Ollama
- 每次通话生成转写、摘要、情绪与跟进事项

## 适用场景

- 给诊所/理发店/律所等配置自动接听预约的电话接待
- 在官网挂一行脚本的聊天窗承接预约与咨询
- 自托管接收 SMS 与 WhatsApp 咨询并统一管理

## 场景标签

`聊天机器人` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: ### The open-source AI receptionist
> L5: Answers your phone, website chat, SMS and WhatsApp.
> L69: AIVA works with Claude and with any API that speaks the OpenAI chat format and supports tool calling.

## 星数曲线

```mermaid
xychart-beta
    title "7XLabs/Aiva 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-31", "2027-01-02"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-12-25 18 → 2027-01-02 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d4ba31b7eebf` · [字段定义](../../DATASET.md)*
