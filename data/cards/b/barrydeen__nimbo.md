# barrydeen/nimbo

⭐ 4 · Kotlin · MIT · 推送 2026-12-14 · [GitHub](https://github.com/barrydeen/nimbo) · 个人维护

**自托管 Markdown 知识库与文件盘，附带 OpenAI 兼容 agent**

基于 Rust/Svelte/SQLite 的自托管知识库与文件盘：笔记为磁盘上的 .md 文件，支持 wikilinks、全文检索（SQLite FTS5/BM25）、乐观并发、文件上传与内容提取、公开分享链接。内置 agent 层：连接 OpenAI 兼容提供商（API key 静态加密），检索库内文档后流式回答，右侧栏工具调用助手以可审阅 diff 形式提出编辑，需用户接受才写入。配套 Kotlin Android 应用做文件夹备份与只读浏览。部署为单容器 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- vault-grounded 流式问答，回答前检索相关文档
- 工具调用助手生成可审阅 diff 草稿，Apply/Discard/Undo 的人工确认流程
- 图像自动生成描述（通过指派的视觉模型索引文件）
- Android 配套应用：文件夹备份、媒体库与只读 vault 查看

## 适用场景

- 自托管管理个人 Markdown 笔记库并与 Obsidian 等编辑器配合
- 手机相册和文件夹定时备份到自己的服务器
- 对库内文档进行检索式对话和辅助写作
- 自建私人文件盘并生成可撤销的公开分享链接

## 场景标签

`知识库管理` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L7: Self-hosted, MIT-licensed markdown knowledge base and file drive with first-class
> L17: > LLM settings and an agent layer (vault-grounded chat plus inline writing actions)

## 星数曲线

```mermaid
xychart-beta
    title "barrydeen/nimbo 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-19"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-04 3 → 2026-12-19 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `a9e49376f3d2` · [字段定义](../../DATASET.md)*
