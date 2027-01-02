# dongjb741280/ai-call-center

⭐ 117 · Java · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/dongjb741280/ai-call-center) · [官网](https://dongjb741280.github.io/ai-call-center/) · 个人维护 · 中文 README

**基于 FreeSWITCH 的开源企业呼叫中心系统**

以 FreeSWITCH 为呼叫引擎、Spring Boot/Spring Cloud 为后端、Vue 3 为前端的多租户呼叫中心，提供呼入呼出、ACD 技能组路由、IVR 流程引擎、WebRTC 坐席软电话、外呼任务调度、录音管理（Nginx 分发 + MinIO 存储）与 CRM 集成。AI 部分依赖独立的 IntelliCall-Pro 服务提供语音识别、LLM 对话与语音合成，CRM 通话分析用本地 FunASR 转录并生成中文摘要。部署需自备 MySQL、Redis、Nacos、RabbitMQ、MinIO、FreeSWITCH 及 SIP 中继，仓库不含电话服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FreeSWITCH + Spring Boot 多租户呼叫中心，含 ACD 六种分配策略与 IVR 流程引擎
- 支持 SIP、WebRTC、电话三种坐席登录方式及实时监控统计
- IntelliCall-Pro 独立服务实现 AI 语音机器人、ASR/TTS 与 LLM 对话路由
- CRM 集成支持点击外呼、批量外呼、通话记录同步与 AI 转录摘要

## 适用场景

- 搭建企业客服呼入中心，按技能组智能分配坐席
- 开展批量智能外呼与电话营销任务
- 构建带 AI 语音机器人的 IVR 交互流程
- 在 CRM 中嵌入软电话并自动生成通话摘要

## 场景标签

`语音合成` `语音识别` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L21: Built on FreeSWITCH and Spring Cloud, this multi-tenant call center integrates **CRM** and the **IntelliCall-Pro AI
> L195: - JDK 1.8+

## 星数曲线

```mermaid
xychart-beta
    title "dongjb741280/ai-call-center 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 111 --> 118
    line [115, 112, 114, 115, 116, 117, 117]
```

2026-12-04 115 → 2027-01-02 117（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e6d8524bda9e` · [字段定义](../../DATASET.md)*
