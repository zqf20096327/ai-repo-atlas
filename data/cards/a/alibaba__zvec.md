# alibaba/zvec

⭐ 16,323 · C++ · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/alibaba/zvec) · [官网](https://zvec.org) · 组织维护 · 中文 README

**嵌入应用内的轻量向量数据库，供开发者做相似度检索**

进程内（in-process）向量数据库，以 SDK 库形式直接嵌入应用运行，无需独立服务器。功能覆盖稠密/稀疏向量索引、原生全文检索、向量+全文+结构化过滤的混合查询、WAL 持久化与多进程并发读。提供 Python/Node.js/Go/Rust/Java/Dart 六种官方 SDK，覆盖 Linux/macOS/Windows/Android/iOS 平台，另有面向人与 AI agent 的 zvec-grep 检索 CLI 和可视化调试工具 Zvec Studio。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 2.0 天,年发版 12,35 位贡献者
- 涨星:近 1 天 **+4**(自 20261016 起算)
- 安装:pypi 包 `zvec` 月下载 30,918
- 平台:WINDOWS / MACOS / LINUX / ANDROID / IOS · 协议:—

## 能力要点

- 进程内库形态：纯本地运行，无服务器、无配置
- 稠密+稀疏向量、多向量查询，索引类型覆盖内存到磁盘（HNSW/IVF/DiskANN 等）
- 混合检索：向量相似度、全文检索与结构化过滤融合于单次查询
- 六种语言官方 SDK，覆盖移动端与边缘设备

## 适用场景

- 在应用内本地存储与检索 embedding，无需部署独立数据库
- 为 RAG 或 agent 记忆构建向量+全文混合检索层
- 在边缘设备或移动端做本地相似度搜索

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L20: **Zvec** is an open-source, in-process vector database — lightweight, lightning-fast, and designed to embed directl
> L44: - **Runs Anywhere**: As an in-process library, Zvec runs wherever your code runs — notebooks, servers, CLI tools, o
> L52: |Python|`pip install zvec`|Source|

## 星数曲线

```mermaid
xychart-beta
    title "alibaba/zvec 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 16201 --> 16333
    line [16212, 16224, 16226, 16231, 16235, 16242, 16244, 16250, 16260, 16265, 16268, 16273, 16275, 16274, 16281, 16289, 16296, 16300, 16302, 16304, 16307, 16315, 16322, 16320, 16318, 16321, 16321]
```

2026-11-08 16,212 → 2026-12-08 16,321（+109）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `bcaec1192876` · [字段定义](../../DATASET.md)*
