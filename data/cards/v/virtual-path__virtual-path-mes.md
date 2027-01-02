# virtual-path/virtual-path-mes

⭐ 11 · Java · MIT · 推送 2027-01-01 · [GitHub](https://github.com/virtual-path/virtual-path-mes) · [官网](https://virtual-path.github.io/virtual-path-mes/) · 组织维护 · 中文 README

**面向离散制造企业的开源 MES 平台，含3D数字孪生与AI助手**

基于 Spring Cloud 微服务的云原生制造执行系统（MES），覆盖工单全生命周期、BOM 物料管理、APS 排产看板、质检与 SPC、SN 正反向追溯、告警中心等制造业务模块。通过 .NET 8 网关接入 MQTT/Modbus TCP/OPC UA/SECS-GEM 设备数据并写入 Kafka，前端以 Three.js 呈现实时 3D 数字孪生。AI 部分为 FastAPI 推理服务：LightGBM/XGBoost 质量与故障预测、GLM-4 function-calling Agent、RAG 设备手册检索，写操作需确认令牌。提供英文/简体中文双语界面，MIT 许可，通过 npm 启动器与 Docker Compose 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Spring Cloud 微服务架构，6 个 Java 微服务加 .NET 8 设备网关与 FastAPI AI 服务
- 内置 Modbus TCP / OPC UA / SECS-GEM (HSMS-SS) 协议适配器，数据经 Kafka 转发
- Three.js 实时 3D 工厂/设备数字孪生与 WebSocket 推送
- GLM-4 function-calling AI Agent、RAG 设备手册检索与 LightGBM/XGBoost 质量预测

## 适用场景

- 管理离散制造的工单、报工审批、BOM 领退料与库存过账
- 通过 3D 数字孪生实时监控车间设备状态与利用率
- 对质检数据做 SPC 分析与 SN 级正反向追溯
- 用自然语言 AI 助手查询产线数据并做告警根因分析

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: **Open-source MES for discrete manufacturing — 3D digital twin, AI Agent and bilingual operations in one platform.**
> L39: **Virtual Path MES** is an open-source, cloud-native Manufacturing Execution System built for discrete manufacturin
> L57: |**AI Production Assistant**|FastAPI inference service with LightGBM / XGBoost models (ONNX-ready), GLM-4 function-

## 星数曲线

```mermaid
xychart-beta
    title "virtual-path/virtual-path-mes 星数(近 3 点)"
    x-axis ["2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-30 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `359d8652be9c` · [字段定义](../../DATASET.md)*
