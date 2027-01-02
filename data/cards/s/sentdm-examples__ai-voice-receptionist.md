# sentdm-examples/ai-voice-receptionist

⭐ 41 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/sentdm-examples/ai-voice-receptionist) · [官网](https://docs.sent.dm) · 组织维护

**物业夜间 AI 语音接待员：接听租户电话、建工单并短信回执**

面向物业管理方的下班后维修热线示例应用：租户拨打 Sent 绑定号码后，Sent 负责语音转文字与文字转语音，由用户自选的语言模型驱动对话，应用在代码中强制执行安全与分诊规则（四个安全问题、紧急转接、重复工单合并、每号码频次上限）。支持常驻模式（Render/Docker）与 Serverless 模式（Vercel）两种部署方式，附管理页面、通话记录与 Webhook 事件处理。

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

- Sent 承担 STT/TTS，语言模型驱动对话，安全规则在代码中强制执行
- 四种安全问题优先询问，任一为是即紧急转接值班电话
- 支持常驻（Render/Docker）与 Serverless（Vercel）两种部署模式
- 带管理页面：工单状态流转、通话记录、留言管理

## 适用场景

- 为物业管理处搭建下班后维修报修热线
- 租户来电自动生成工单并以短信发送工单号
- 燃气/火灾等紧急情况自动转接值班人员

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: An after hours maintenance line for property managers. A tenant calls a Sent number. The assistant says it is an AI,
> L70: Stack: Python 3.12 with one asyncio loop, FastAPI and uvicorn, static HTML with plain JavaScript modules, `sentdm-v
> L1: AI voice receptionist: an after hours maintenance line that triages tenant calls, logs a work order and texts the ti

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `b54aa8358bc0` · [字段定义](../../DATASET.md)*
