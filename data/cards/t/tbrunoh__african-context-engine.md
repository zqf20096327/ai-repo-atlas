# tbrunoh/african-context-engine

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/tbrunoh/african-context-engine) · [官网](https://tbrunoh.github.io/ace/) · 个人维护

**为无法装 App 的非洲用户提供 USSD/SMS 可溯源问答与应急号码**

ACE 是一个面向非洲用户的本地知识问答引擎：无需语言模型与 API key 即可运行，通过 USSD、SMS/RCS、语音与 WhatsApp 回答农业、健康、市场等 98 条经核查的事实，并给出已验证的 34 国应急与求助电话（110 个，每周复核）。答案逐条指向公开来源；可选接入 LLM 时做事实校验与回退。安全栏在检索与模型之前拦截 32 种语言的紧急求助消息；Scam Shield 解释可疑移动支付消息。提供 CLI、API 与 MCP server，云端部署含月度消费上限。状态为 preview：未接入真实运营商短号，翻译与安全语料仍待专家审校。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 34 国 32 语言、无模型无 API key 运行，答案逐条溯源
- 安全栏先于检索/模型识别紧急消息并给出该国已验证号码
- Scam Shield 用 32 种语言解释可疑 M-PESA 类消息
- MCP server 供任意 AI 助手查询带引用的非洲语境知识

## 适用场景

- 让功能手机用户经 USSD/SMS 获得可溯源的农事与健康指引
- 在任何渠道获取 34 国经复核的应急与求助电话
- 把非洲语境知识接入自己的 AI 助手（MCP/API）
- 识别并解释可疑的移动支付短信

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L9: **Checked, local, citable knowledge for Africa, on any phone.**
> L13: ACE answers the questions that matter to people who will never install an app: a farmer whose maize is being eaten,
> L58: |**MCP server**|Any AI assistant can ask ACE for cited African context, scam checks and emergency numbers|`mcp_serv

## 星数曲线

```mermaid
xychart-beta
    title "tbrunoh/african-context-engine 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `309ff09e9613` · [字段定义](../../DATASET.md)*
