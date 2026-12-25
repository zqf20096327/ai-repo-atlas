# dongjb741280/ai-call-center

⭐ 115 · Java · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/dongjb741280/ai-call-center) · [官网](https://dongjb741280.github.io/ai-call-center/) · 个人维护 · 中文 README

**基于 FreeSWITCH 的开源呼叫中心：呼入呼出、ACD、IVR、WebRTC 坐席**

以 FreeSWITCH 为呼叫引擎、Spring Boot/Spring Cloud 为后端、Vue 3 为前端的多租户呼叫中心系统。功能覆盖人工呼入呼出、转接/保持/静音、ACD 六种分配策略、技能组队列、IVR 流程引擎、外呼任务引擎、实时监控与报表导出，并提供 CRM 集成（记录点击拨号、通话记录同步、录音回放、批量外呼）。AI 部分由独立服务 IntelliCall-Pro 承担：语音识别、LLM 对话与语音合成，管理员发布机器人版本并配置到呼入路由，引擎不可用时回退到人工技能组。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ACD 智能路由（最少接听/最短通话/最长就绪/随机/轮询/自定义六种策略）
- IVR 流程引擎按节点图执行播放/收号/转接
- IntelliCall-Pro 独立 AI 服务承担 ASR、LLM 对话与 TTS，支持版本发布与回退技能组
- CRM 集成：点击拨号、通话记录同步、录音回放、批量外呼与跟进分配

## 适用场景

- 搭建企业客服中心的呼入接听与坐席管理
- 运行智能外呼任务做批量客户跟进
- 将 AI 语音机器人接入呼入路由并在必要时转人工
- 在 CRM 中直接发起通话并管理通话记录与录音

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: 基于 FreeSWITCH、Spring Boot 和 Vue 3 的开源呼叫中心系统，支持多租户、人工呼入呼出、智能外呼任务、ACD 技能组路由、IVR、WebRTC 坐席与录音管理，适用于企业客服和外呼业务，也可作为 AI 语音
> L24: - IntelliCall-Pro runs as a separate service for speech recognition, LLM conversations, and speech synthesis. Admin
> L124: - **Route types** (`cc_vdn_config.route_type`): skill group / playback / IVR / agent / outbound / AI bot (6)

## 星数曲线

```mermaid
xychart-beta
    title "dongjb741280/ai-call-center 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-04", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 111 --> 116
    line [113, 114, 115, 112, 114, 115, 115]
```

2026-11-26 113 → 2026-12-25 115（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `6716bd0f3044` · [字段定义](../../DATASET.md)*
