# rknightion/paperless-ngx-dedupe

⭐ 30 · TypeScript · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/rknightion/paperless-ngx-dedupe) · [官网](https://m7kni.io/paperless-ngx-dedupe/) · 个人维护

**Paperless-NGX 用户的近似重复文档检测与审核工具**

面向 Paperless-NGX（v2/v3）自托管用户的重复文档查找工具：将文档库同步到本地 SQLite，用 MinHash 与 LSH 索引检测精确哈希遗漏的近似重复（重扫描件、OCR 差异、模板化账单），在 Web UI 中提供并排 OCR 文本对比与批量处理。可选 AI 元数据提取通过 OpenAI、Cloudflare AI Gateway 或 OpenAI 兼容本地服务器建议标题、通信方、标签等，需审核确认后应用，默认不自动修改 Paperless-NGX 数据，支持只读模式。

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

- MinHash/LSH 指数检测近似重复，O(n log n) 候选对
- 模板感知评分，区分共享样板文本与真实重复
- 审核优先工作流：并排 OCR 文本 diff、批量向导、回收站撤销
- 单容器部署，内置 SQLite，无需 Redis 或外部数据库

## 适用场景

- 查找 Paperless-NGX 中重扫描或 OCR 差异产生的近似重复文档
- 批量清理重复账单、发票等模板化文档
- 用 AI 建议补全文档标题、标签与通信方并逐项审核

## 场景标签

 · 领域:文档管理/自托管工具

## 证据(README 行号)

> L10: Paperless NGX Dedupe is a self-hosted duplicate finder and optional AI metadata companion for Paperless-NGX (v2 and
> L68: - **Structured classification** - suggests titles, correspondents, document types, tags, and existing Paperless cus

## 星数曲线

```mermaid
xychart-beta
    title "rknightion/paperless-ngx-dedupe 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-05", "2026-12-13", "2026-12-23"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-11-24 28 → 2026-12-23 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `0b5fc8e7b27a` · [字段定义](../../DATASET.md)*
