# rknightion/paperless-ngx-dedupe

⭐ 30 · TypeScript · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/rknightion/paperless-ngx-dedupe) · [官网](https://m7kni.io/paperless-ngx-dedupe/) · 个人维护

**为 Paperless-NGX 自托管用户查找并复核近似重复文档**

自托管的 Paperless-NGX 伴生工具：将文档库同步到本地 SQLite，用 MinHash 与 LSH 索引在 O(n log n) 时间内找出精确哈希遗漏的近似重复（重扫描件、OCR 差异、模板化账单），带样例感知评分以区分共享模板与真实重复。提供并排 OCR 文本对比的 Web UI 与 REST API，所有删除与 AI 元数据建议均需人工确认，支持只读模式。单容器部署，内嵌 SQLite，无需 Redis 或外部数据库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MinHash/LSH 近似重复检测与样例感知评分
- Web UI 并排 OCR 文本对比、批量处理向导与回收站撤销
- 可选 AI 元数据建议（标题/通信方/文档类型/标签）需逐字段确认
- 单容器部署，支持 OpenTelemetry 与 Prometheus 指标

## 适用场景

- 清理 Paperless-NGX 库中重扫描产生的近似重复文档
- 批量审阅并解决重复文档组
- 用 AI 建议补充文档元数据并人工复核

## 场景标签

 · 领域:文档管理/去重工具

## 证据(README 行号)

> L10: Paperless NGX Dedupe is a self-hosted duplicate finder and optional AI metadata companion for Paperless-NGX (v2 and
> L66: ### Optional AI metadata extraction
> L68: - **Structured classification** - suggests titles, correspondents, document types, tags, and existing Paperless cus

## 星数曲线

```mermaid
xychart-beta
    title "rknightion/paperless-ngx-dedupe 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-05", "2026-12-13", "2026-12-24"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-11-25 28 → 2026-12-24 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c3c50ed3b637` · [字段定义](../../DATASET.md)*
