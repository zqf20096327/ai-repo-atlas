# dongjb741280/ai-call-center

⭐ 114 · Java · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/dongjb741280/ai-call-center) · [官网](https://dongjb741280.github.io/ai-call-center/) · 个人维护

**基于 FreeSWITCH 的企业呼叫中心系统**

基于 FreeSWITCH、Spring Boot 和 Vue 3 的呼叫中心系统，提供呼入呼出、ACD 技能组路由、IVR 流程引擎、外呼任务调度、多租户管理、WebRTC 坐席软电话与录音管理（经 Nginx/MinIO 上传）。面向企业客服与外呼场景，定位为大规模人工呼叫平台或 AI 无人值守外呼的呼叫底座；纯 AI 无人值守版本由另一仓库 IntelliCall-Pro 承担。部署需自建 MySQL、Redis、Nacos、RabbitMQ、MinIO 与 FreeSWITCH，仓库不含电话线路服务，外呼需自备 SIP trunk。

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

- ACD 六种分配策略与 VIP 队列、溢出、记忆坐席机制
- IVR 流程引擎解析 cc_ivr_workflow 按节点执行播放/收号/转接
- 独立外呼调度引擎支持巡航/预测式节奏与租约恢复
- CRM 集成：点击外呼、通话记录同步、录音回放与 AI 转写摘要（需外部分析服务）

## 适用场景

- 搭建多租户企业客服呼叫中心
- 批量外呼任务执行与结果跟踪
- 结合 CRM 从业务记录发起通话并回听录音

## 场景标签

 · 领域:通信/呼叫中心

## 证据(README 行号)

> L3: 基于 FreeSWITCH、Spring Boot 和 Vue 3 的开源呼叫中心系统，支持多租户、人工呼入呼出、智能外呼任务、ACD 技能组路由、IVR、WebRTC 坐席与录音管理，适用于企业客服和外呼业务，也可作为 AI 语音
> L21: This is an AI call center solution built on a microservices architecture, integrating FreeSwitch as the call engine
> L23: > This project is primarily intended for large-scale human inbound and outbound calling scenarios, or as the founda

## 星数曲线

```mermaid
xychart-beta
    title "dongjb741280/ai-call-center 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-28", "2026-12-04", "2026-12-16", "2026-12-18"]
    y-axis "stars" 111 --> 116
    line [113, 114, 115, 112, 114]
```

2026-11-19 113 → 2026-12-18 114（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b023c7154424` · [字段定义](../../DATASET.md)*
