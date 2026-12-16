# jakobneri/Blossom

⭐ 3 · Rust · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/jakobneri/Blossom) · 个人维护

**自托管 AI 记忆库：笔记与智能体知识统一存入 3D 知识图谱**

Blossom 是一个自托管服务器，将用户笔记与 AI 智能体学到的知识集中存储：Markdown 笔记与智能体写入的事实分开管理，写入带版本、审计日志与软删除；结构由智能体生成，搜索与相似度用本地嵌入模型，服务器本身不调用 LLM。智能体通过 MCP（含 OAuth）读写，Web、Android、macOS 客户端浏览编辑。单个 Rust 二进制加 SQLite，可在 Raspberry Pi 5 上以低于 50 MB 内存运行。源码镜像目前为私有，拉取需 GitHub token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- MCP 服务器（OAuth 2.1）供 Claude、Gemini CLI 等 MCP 客户端读写记忆
- 本地嵌入实现搜索与相似度，服务器本身不依赖 LLM
- 3D 知识图谱展示用户、主题、实体与链接
- 智能体写入带版本、审计日志、软删除与乐观锁，导入内容标记防提示注入

## 适用场景

- 让 Claude/Gemini 等智能体长期记忆与检索个人项目和笔记
- 自托管管理个人知识库并在 3D 图谱中浏览关联
- 给智能体导入代码仓库并检索、解释代码结构
- 树莓派等低功耗设备上运行私有记忆服务

## 场景标签

`Agent 记忆` `知识库管理` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L10: Blossom stores your notes and the things your AI agents learn about you and your projects. Agents read and write ov
> L14: - **MCP for agents**: Claude, Gemini CLI and any MCP client can recall, search, write and link. Imported content is
> L50: - **`blossomd`**: one Rust binary (tokio, axum) with REST API, MCP server, OAuth 2.1 server, workers and embedded w

## 星数曲线

```mermaid
xychart-beta
    title "jakobneri/Blossom 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-16"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-16 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `54cb65f0f508` · [字段定义](../../DATASET.md)*
