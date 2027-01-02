# sentdm-examples/ai-voice-receptionist

⭐ 41 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/sentdm-examples/ai-voice-receptionist) · [官网](https://docs.sent.dm) · 组织维护

**小商户的 AI 电话前台：接听来电、预约并短信确认**

基于 Sent 语音服务的 Python 电话接待应用：Sent 负责语音转文字与文字转语音，由用户自选的语言模型驱动对话，预约时段通过读取真实日历的工具返回，营业时间、最短提前量、每号码一约等业务规则在代码中强制校验。支持 Render/Docker 常驻模式与 Vercel Serverless 模式，共用同一套代码；含管理页面（通话记录、预约状态、就绪检查）与浏览器直接呼叫功能。需要 Sent 账号与语言模型 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Sent Voice Agents SDK 对接：WebSocket 常驻连接或 Vercel Serverless 每呼连接两种模式
- LLM 只产出对话，业务规则（时段、营业时间、防重复预约）由代码工具强制执行
- 预约后经 Sent API 发送幂键短信确认，失败可管理页重发
- doctor 就绪检查与浏览器麦克风呼叫，无需电话即可试听

## 适用场景

- 诊所或小店面无人接电话时自动应答并完成预约
- 防止电话机器人编造可预约时段
- 为通话预约系统加上短信确认与通话转写记录

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: This repository is a phone receptionist for a small business. It answers calls to a Sent number, finds out what the 
> L61: The app speaks the Sent voice protocol in one of two ways. Always on, it holds one WebSocket open to Sent. Serverle
> L116: |Language model|Anthropic Messages API or any OpenAI compatible endpoint, over `httpx`|

## 星数曲线

```mermaid
xychart-beta
    title "sentdm-examples/ai-voice-receptionist 星数(近 8 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-17", "2026-12-22", "2026-12-23", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 20
    line [3, 4, 6, 5, 8, 12, 19, 19]
```

2026-12-09 3 → 2027-01-02 19（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `6fa0101ed98e` · [字段定义](../../DATASET.md)*
