# Epistates/turbovault

⭐ 164 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Epistates/turbovault) · 个人维护

**让 AI agent 安全读写 Obsidian 仓库的 MCP 服务器与 Rust SDK**

单二进制 MCP 服务器加一组 Rust crate：为 AI agent 提供对 Obsidian vault 的受控访问。写入走统一路径（原子重命名+哈希前置条件，或 Git 提交），移动笔记时同步重写指向它的 wikilink、Markdown 链接与 canvas 引用；服务前对比上次索引增量更新，覆盖 Obsidian、同步客户端或 git pull 造成的改动。工具覆盖全文搜索、链接图分析、相似度、frontmatter SQL、canvas/Base/周期笔记等，笔记可作为 MCP 资源订阅，破坏性调用在客户端支持时请求确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制、无运行时依赖，提供预编译二进制与 Docker 镜像
- 统一写入路径：原子重命名+哈希校验，或 Git 后端批量提交
- 服务前增量对比索引，感知外部编辑与云同步仓库的变更
- 56 个工具含搜索/图谱/相似度/frontmatter SQL/canvas/任务/模板

## 适用场景

- 让 Claude Code 或 Claude Desktop 读取、编辑、整理我的 Obsidian 仓库
- 通过 AI agent 批量修复断链、生成索引、检查笔记质量
- 对笔记 frontmatter 做条件查询和 SQL 检索

## 场景标签

`知识库管理` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L11: TurboVault is an MCP server that gives AI agents safe, fast access to Obsidian vaults, and a set of Rust crates for
> L16: - **Built for agents.** Every tool has parameter descriptions, annotations, a typed output schema, paged results an

## 星数曲线

```mermaid
xychart-beta
    title "Epistates/turbovault 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-09", "2026-12-14", "2026-12-23", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 159 --> 165
    line [161, 160, 161, 162, 163, 164, 163, 164, 164]
```

2026-12-04 161 → 2027-01-02 164（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `1186c182ef4c` · [字段定义](../../DATASET.md)*
