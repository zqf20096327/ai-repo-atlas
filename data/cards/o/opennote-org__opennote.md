# opennote-org/opennote

⭐ 28 · Rust · MIT · 推送 2026-12-02 · [GitHub](https://github.com/opennote-org/opennote) · 个人维护

**本地优先的 AI 笔记应用：语义搜索与 MCP 接入 AI 客户端**

纯 Rust 与 GPUI 构建的极简笔记应用：支持关键词与语义搜索、所见即所得 Markdown 编辑、本地运行默认嵌入模型（all-MiniLM-L6-v2，首次启动从 Hugging Face 或 hf-mirror.com 下载）、可选自托管加密同步服务器。内置默认启用的 MCP 服务器，AI 客户端可按可配置的读写权限与范围访问笔记。提供 macOS/Windows/Linux 预编译发布包。项目已宣布停止活跃开发，PR 仍被接受。本地向量存储基于 sqlite-vector，关系存储基于 SQLite。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地优先：笔记与嵌入模型均在本机运行，无需托管 AI 服务
- MCP 服务器默认启用，支持读写权限与访问范围配置
- 关键词与语义双搜索，向量索引可随嵌入模型切换重建
- 提供 macOS/Windows/Linux 三平台预编译发布包

## 适用场景

- 本地管理 Markdown 笔记并按语义含义检索
- 通过 MCP 让本机 AI 客户端读取或整理笔记（如 AI 管理 TODO）
- 自建加密同步服务器实现多设备笔记同步

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L14: - **Keyword and semantic search** — find notes by exact terms or meaning.
> L15: - **Local-first** — store notes and run the default embedding model on your machine, without a hosted AI service.
> L18: - **MCP integration** — connect an AI client to your notebooks, with configurable read/write permissions and access

## 星数曲线

```mermaid
xychart-beta
    title "opennote-org/opennote 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-04", "2026-12-20", "2026-12-25"]
    y-axis "stars" 24 --> 29
    line [25, 26, 27, 28, 28]
```

2026-11-26 25 → 2026-12-25 28（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2e3a95c18d42` · [字段定义](../../DATASET.md)*
