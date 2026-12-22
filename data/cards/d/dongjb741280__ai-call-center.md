# dongjb741280/ai-call-center

⭐ 114 · Java · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/dongjb741280/ai-call-center) · [官网](https://dongjb741280.github.io/ai-call-center/) · 个人维护 · 中文 README

**给企业客服/外呼业务的开源呼叫中心系统**

基于 FreeSWITCH、Spring Boot 与 Vue 3 的微服务呼叫中心，模块含管理 API、呼叫控制、IVR 引擎与外呼任务调度，覆盖呼入呼出、ACD 技能组路由、IVR 流程、WebRTC/SIP 坐席、录音上传与统计报表；面向大规模人工呼入呼出场景，也可作为 AI 语音应用的呼叫底座。部署需自行准备 MySQL、Redis、Nacos、RabbitMQ、MinIO 与 FreeSWITCH，仓库未提供一体化 Compose 栈，MySQL 为唯一提供导入脚本的数据库。AI 无人值守能力在姊妹项目 IntelliCall-Pro，当前为规划阶段。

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

- 多租户、多技能组管理，支持多种 ACD 分配策略（最少接听/最长就绪/轮询等）
- IVR 引擎按节点图执行播放/收号/转接，VDN 支持按星期与时间段选路
- 坐席支持 SIP、WebRTC、话机多种登录方式，实时状态监控与 Excel 报表导出
- 与 CRM 集成提供点击外呼、软电话嵌入、批量外呼与录音回放

## 适用场景

- 搭建企业客服呼入中心，按技能组排队与 VIP 优先级分配坐席
- 执行批量外呼任务并跟踪跟进状态
- 作为 AI 语音应用的呼叫底座接入 ASR/LLM/TTS 服务

## 场景标签

 · 领域:通信/呼叫中心

## 证据(README 行号)

> L3: 基于 FreeSWITCH、Spring Boot 和 Vue 3 的开源呼叫中心系统，支持多租户、人工呼入呼出、智能外呼任务、ACD 技能组路由、IVR、WebRTC 坐席与录音管理，适用于企业客服和外呼业务，也可作为 AI 语音
> L23: > This project is primarily intended for large-scale human inbound and outbound calling scenarios, or as the founda
> L181: IntelliCall-Pro will run as an independent AI service. Operators will configure models, voices, prompts, greetings

## 星数曲线

```mermaid
xychart-beta
    title "dongjb741280/ai-call-center 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-28", "2026-12-04", "2026-12-16", "2026-12-18", "2026-12-22"]
    y-axis "stars" 111 --> 116
    line [113, 114, 115, 112, 114, 114]
```

2026-11-23 113 → 2026-12-22 114（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `01b4f77bbf0f` · [字段定义](../../DATASET.md)*
