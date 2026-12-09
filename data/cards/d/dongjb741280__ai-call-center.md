# dongjb741280/ai-call-center

⭐ 115 · Java · GPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/dongjb741280/ai-call-center) · [官网](https://dongjb741280.github.io/ai-call-center/) · 个人维护 · 中文 README

**面向企业客服/外呼业务的开源呼叫中心系统，可作为 AI 语音应用底座**

基于 FreeSWITCH 呼叫引擎与微服务架构（Spring Boot、Spring Cloud + Nacos）的呼叫中心系统，分为 voxai-common/admin/call/ivr/dialer 等模块，提供呼入呼出、VDN 路由、IVR 流程引擎、ACD 六种分配策略、技能组与坐席管理、实时监控与 Excel 报表导出。坐席可通过 SIP、WebRTC 或手机登录，前端为 Vue3 + JsSIP 软电话。部署需自备 MySQL、Redis、Nacos、RabbitMQ、MinIO 与 FreeSWITCH，仓库未提供一体化 Compose 栈，也不含电话线路服务；README 定位为大规模人工呼入呼出或 AI 无人值守外呼的基础。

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

- FreeSWITCH 呼叫引擎 + 微服务架构，多公司与多技能组管理
- ACD 六种分配策略与优先/VIP 队列、溢出与历史坐席匹配
- IVR 流程引擎按节点图执行播放/收号/转接
- WebRTC 网页坐席与录音文件上传 MinIO

## 适用场景

- 搭建企业多租户客服呼入中心
- 管理外呼任务与坐席技能组路由
- 作为 AI 语音应用的呼叫底座接入

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: 基于 FreeSWITCH、Spring Boot 和 Vue 3 的开源呼叫中心系统，支持多租户、人工呼入呼出、智能外呼任务、ACD 技能组路由、IVR、WebRTC 坐席与录音管理，适用于企业客服和外呼业务，也可作为 AI 语音
> L23: > This project is primarily intended for large-scale human inbound and outbound calling scenarios, or as the founda
> L71: - **Call engine**: FreeSwitch

## 星数曲线

```mermaid
xychart-beta
    title "dongjb741280/ai-call-center 星数(近 10 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-28", "2026-12-04", "2026-12-09"]
    y-axis "stars" 14 --> 124
    line [23, 26, 93, 100, 101, 100, 113, 114, 115, 115]
```

2026-11-10 23 → 2026-12-09 115（+92）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `26c11933bfd2` · [字段定义](../../DATASET.md)*
