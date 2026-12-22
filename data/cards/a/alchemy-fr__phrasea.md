# alchemy-fr/phrasea

⭐ 31 · PHP · MIT · 推送 2026-12-21 · [GitHub](https://github.com/alchemy-fr/phrasea) · [官网](https://phrasea.com) · 组织维护

**面向组织的开源数字资产管理（DAM）平台**

由 Alchemy 开发的开源 DAM 平台（Phraseanet 的后继项目），核心 Databox 提供工作区/集合/资产与细粒度权限控制，从源文件读取元数据并按工作流处理；搜索基于 Elasticsearch 并以 AQL 查询语言共享于 API 与界面；Expose 模块发布资产，Uploader 提供大文件分片上传。集成 AWS Rekognition/Transcribe/Translate、Happyscribe、Remove.bg 等 AI 与外部服务。架构为 Symfony API + React 客户端，经 RabbitMQ 走 Messenger worker，以 Docker Compose 或 Kubernetes Helm 部署，本地部署需约 6 核 16 GB 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Databox 核心：工作区/集合/资产访问控制与元数据批量编辑
- 基于 Elasticsearch 的全文/分面/建议搜索，AQL 查询语言
- 内置 AI 集成：AWS Rekognition、Transcribe、Translate 等
- Docker Compose 与 Kubernetes Helm 两种部署方式

## 适用场景

- 为组织搭建自托管的数字资产管理系统
- 对媒体资产做细粒度的用户/组权限管控
- 在资产入库流程中接入转写、翻译、标签识别等 AI 服务

## 场景标签

`工作流自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L16: Phrasea is an open-source Digital Asset Management (DAM) platform for organizations that need
> L18: integrations with external tools and AI providers, and runs as SaaS, on-premise or in hybrid mode.
> L63: - AWS Rekognition, AWS Transcribe, AWS Translate

## 星数曲线

```mermaid
xychart-beta
    title "alchemy-fr/phrasea 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-28", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-22"]
    y-axis "stars" 25 --> 32
    line [26, 27, 28, 29, 30, 31, 31]
```

2026-11-23 26 → 2026-12-22 31（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `6923cff9ad5e` · [字段定义](../../DATASET.md)*
