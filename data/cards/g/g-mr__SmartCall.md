# g-mr/SmartCall

⭐ 38 · Java · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/g-mr/SmartCall) · [官网](https://qidiangk.com) · 组织维护 · 中文 README

**开源 AI 呼叫中心系统，供企业搭建 AI 客服热线与外呼**

一套支持私有化部署的 AI 呼叫中心系统，由 Spring Boot 呼叫应用、Asterisk 电话接入、LiveKit 会话框架和 Python 语音 Agent 组成。AI 通过工具调用查询订单系统或知识库，支持语音打断、转人工、拖拽式 IVR 流程编排（商业版）与 API 外呼。ASR、LLM、TTS 可跨厂商组合配置。开源版通过配置文件和 API 管理，不含 Web 管理后台；管理后台、可视化 IVR 编辑器等在商业版单独授权。可用 Docker Compose 部署或嵌入已有 Spring Boot 项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Asterisk AudioSocket 接入 SIP 来电，AI 通过工具调用对接订单系统与知识库
- ASR/LLM/TTS 跨厂商组合，适配器支持百炼、DeepSeek、阿里云 NLS、豆包 TTS 和 OpenAI 兼容接口
- 支持语音打断、误打断恢复、静默引导，可开启回声消除与回复预生成
- 提供 smart-voice-realtime Maven 依赖，声明一个 Bean 即可接入已有 Spring Boot 项目

## 适用场景

- 搭建客服热线，让 AI 接听来电、查询订单并转接人工
- 由业务系统逐通发起预约确认和售后回访外呼
- 通过 Asterisk 对接现有 SIP 中继，私有化处理通话数据

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: **SmartCall 是一套完整的 AI 呼叫中心系统，支持私有化部署。** 你可以用它搭建客服热线，让 AI 接听来电、查询订单、转接人工，也可以从业务系统发起外呼，完成预约确认和售后回访。
> L21: - **客服热线**通过 Asterisk 接入 SIP 来电。AI 可通过工具调用查询订单系统或知识库。需要人工处理时，调用转接接口将来电转到分机或队列。
> L233: 不需要。SmartCall 开源版采用 Apache-2.0 许可，遵守许可条款即可商用、修改和分发。商业版的管理后台、可视化 IVR 编辑器和坐席工作台等模块单独授权。

## 星数曲线

```mermaid
xychart-beta
    title "g-mr/SmartCall 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-31"]
    y-axis "stars" 24 --> 39
    line [25, 26, 27, 28, 30, 31, 32, 34, 36, 38]
```

2026-12-02 25 → 2026-12-31 38（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fc463ad779bf` · [字段定义](../../DATASET.md)*
