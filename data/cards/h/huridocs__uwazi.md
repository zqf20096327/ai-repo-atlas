# huridocs/uwazi

⭐ 332 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/huridocs/uwazi) · [官网](http://www.uwazi.io) · 组织维护

**面向人权组织的文档收藏管理与共享的 Web 数据库应用**

Uwazi 是由 HURIDOCS 发起的 Web 端开源数据库应用，用于采集、组织与共享文档收藏，重点面向文档管理场景，已支持数十家人权组织使用。安装依赖包括 Node.js 20、ElasticSearch 8.18、MongoDB 7（副本集模式）、mongosh、Yarn 4、pdftotext 与 libvips；基础设施组件可通过 Docker Compose 启动，开发模式经 git clone 源码后以 yarn 命令运行。README 另提及信息提取功能需配合外部服务，并给出最低 4GB 内存、2 核 CPU、20GB 磁盘的部署要求。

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

- 文档收藏的采集、组织与共享，聚焦文档管理
- 基础设施（ElasticSearch/MongoDB/Redis/Minio）提供 Docker Compose 启动方式
- 信息提取功能通过外部服务实现（测试需 dummy service 模拟）
- 支持 Jest/Cypress/Puppeteer 多套测试流程

## 适用场景

- 为 NGO 或人权组织搭建可检索的文档收藏库
- 在内网本地部署管理大量文本与多媒体资料
- 按全文检索组织 PDF 等文档集合

## 场景标签

 · 领域:文档管理/知识库

## 证据(README 行号)

> L7: Uwazi is a flexible database application to capture and organise collections of information with a particular focus 
> L171: Cypress tests that use our Information Extraction features need to run Uwazi together with a dummy service that mi
> L192: - 4 GB of RAM (reserve 2 for Elastic and 2 for everything else)

## 星数曲线

```mermaid
xychart-beta
    title "huridocs/uwazi 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 330 --> 335
    line [331, 332, 333, 334, 333, 332, 332]
```

2026-12-03 331 → 2027-01-01 332（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `bf8e587ebc9c` · [字段定义](../../DATASET.md)*
