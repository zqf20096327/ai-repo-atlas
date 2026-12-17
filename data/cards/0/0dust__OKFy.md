# 0dust/OKFy

⭐ 75 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/0dust/OKFy) · 个人维护

**把文档转成 agent 可检索知识包的本地 MCP 工具**

OKFy 将文档网站和 Markdown/MDX 文件夹转换为 Open Knowledge Format v0.1 格式的知识包：带类型和链接的 Markdown 文件，可人工检查、可 Git diff。通过本地只读 MCP 服务器（stdio）供 Claude、Codex、Cursor 等 agent 搜索概念、读取章节、跟随链接并返回原始来源引用。检索为确定性词法搜索，无需嵌入服务或 LLM API key，无托管索引，数据和刷新状态留在本机；支持 stale-while-refresh 后台刷新与 Obsidian 仓库导入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文档网站/Markdown 导入为可检查、Git 可 diff 的 OKF 知识包
- 本地只读 MCP 服务器（stdio），提供 search/read/neighbors 等 6 个工具
- 确定性词法搜索，无需嵌入服务或 LLM API key
- 保留来源 URL/文件引用，支持 stale-while-refresh 自动刷新

## 适用场景

- 让编码 agent 按需检索文档而非一次性塞满上下文
- 团队以 Git 方式审阅和版本化 agent 可用知识
- 将 Obsidian 仓库导入为 agent 可读的知识库
- 本地管理多个项目文档源并统一通过一个 MCP 服务器提供

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L25: OKFy turns documentation websites and Markdown folders into Open Knowledge Format v0.1-conformant bundles: typed, l
> L57: No embedding service or LLM API key is required. Website sources are cached under `~/.okfy` and can refresh when st
> L79: |OKFy|Typed, linked Markdown on disk, deterministic lexical search, visible source references, and local MCP access

## 星数曲线

```mermaid
xychart-beta
    title "0dust/OKFy 星数(近 3 点)"
    x-axis ["2026-11-18", "2026-12-03", "2026-12-17"]
    y-axis "stars" 73 --> 76
    line [74, 75, 75]
```

2026-11-18 74 → 2026-12-17 75（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5ff4f5163ab8` · [字段定义](../../DATASET.md)*
