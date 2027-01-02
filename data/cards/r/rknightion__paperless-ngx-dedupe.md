# rknightion/paperless-ngx-dedupe

⭐ 33 · TypeScript · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/rknightion/paperless-ngx-dedupe) · [官网](https://m7kni.io/paperless-ngx-dedupe/) · 个人维护

**为 Paperless-NGX 用户查找近重复文档并辅助元数据整理**

自托管的 Paperless-NGX 配套工具：将文档库增量同步到本地 SQLite，用 MinHash 与 LSH 索引检测近重复文档（扫描重拍、OCR 差异、含模板套话的账单等精确哈希无法命中的情形），在 Web UI 中提供并排 OCR 文本 diff、相似度图、批量处理与撤销，所有删除与 AI 建议需人工确认后才写入上游，支持只读模式。可选地用 OpenAI 或本地兼容服务器生成标题、通信方、文档类型等元数据建议。单容器部署，无需 Redis 或外部数据库。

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

- MinHash + LSH 索引，O(n log n) 检测近重复
- 模板感知评分：对仅共享套话的文档对降权
- 并排 OCR diff 的 review-first 流程，含只读模式与撤销
- 可选 AI 元数据建议，支持 OpenAI 与本地兼容服务器（如 Ollama）

## 适用场景

- 清理 Paperless-NGX 中重复扫描的文档
- 用 AI 建议批量补全文档标题、标签与通信方
- 在执行删除前以只读模式评估重复情况

## 场景标签

 · 领域:文档管理/自托管工具

## 证据(README 行号)

> L10: Paperless NGX Dedupe is a self-hosted duplicate finder and optional AI metadata companion for Paperless-NGX (v2 and
> L71: - **Structured classification** - suggests titles, correspondents, document types, tags, and existing Paperless cus

## 星数曲线

```mermaid
xychart-beta
    title "rknightion/paperless-ngx-dedupe 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-13", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 27 --> 34
    line [28, 29, 30, 31, 33, 33]
```

2026-12-04 28 → 2027-01-02 33（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `224aa46b8bae` · [字段定义](../../DATASET.md)*
