# alchemy-fr/phrasea

⭐ 31 · PHP · MIT · 推送 2026-12-18 · [GitHub](https://github.com/alchemy-fr/phrasea) · [官网](https://phrasea.com) · 组织维护

**开源 DAM 数字资产管理平台：组织的资产入库与发布**

Phrasea 是由 Alchemy 开发的开源数字资产管理（DAM）平台，作为 Phraseanet 的后继版本。核心模块包括 Databox（工作区、集合、元数据、访问控制）、基于 Elasticsearch 的全文搜索（AQL 查询语言）、Expose 发布模块、Uploader 大文件分片上传入库，以及服务总览 Dashboard。集成层在工作流中调用 AWS Rekognition/Transcribe/Translate、Happyscribe、Remove.bg 等外部 AI 与处理服务。架构为多个 Symfony API 加 React 客户端，经 RabbitMQ 队列处理长任务，MIT 许可。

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

- Databox 核心提供工作区、嵌套集合、元数据读取与细粒度权限控制
- Elasticsearch 支撑全文检索，AQL 查询语言贯通 API 与保存的搜索
- 集成工作流接入 AWS Rekognition/Transcribe/Translate、Remove.bg 等服务
- Docker Compose 与 Kubernetes/Helm 两种部署方式

## 适用场景

- 组织内部统一管理图片、音视频等数字资产并控制访问权限
- 将资产发布为受密码保护的对外画廊或下载页
- 入库流程自动生成转录、字幕或标签等派生处理

## 场景标签

 · 领域:企业内容/数字资产管理

## 证据(README 行号)

> L16: Phrasea is an open-source Digital Asset Management (DAM) platform for organizations that need
> L63: - AWS Rekognition, AWS Transcribe, AWS Translate

## 星数曲线

```mermaid
xychart-beta
    title "alchemy-fr/phrasea 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-11-28", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-19"]
    y-axis "stars" 25 --> 32
    line [26, 27, 28, 29, 30, 31, 31]
```

2026-11-20 26 → 2026-12-19 31（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6f1587ed26e0` · [字段定义](../../DATASET.md)*
