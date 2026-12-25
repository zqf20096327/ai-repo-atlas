# Synexiom-Labs/nodiom

⭐ 10 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Synexiom-Labs/nodiom) · [官网](https://www.nodiom.md) · 组织维护

**让 AI agent 按结构化路径读写 Markdown 的 Node.js 库**

Nodiom 把 Markdown 解析为树（标题为分支，列表/段落/表格/代码块为节点），通过路径式选择器定位节点执行读、写、追加、删除，编辑只改动目标节点源文本，其余内容保持字节不变。同名标题或内容段匹配多个节点时抛出异常而非取第一个；frontmatter 不参与选择且原样保留；单机通过文件锁支持并发，跨机器共享状态由 Nodiom Cloud 提供。以 npm 库分发，配套 nodiom-mcp MCP 服务器供 agent 在本地文件上调用。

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

- 路径式选择器定位节点，读写不破坏未触及内容，2369 个真实文件往返字节一致
- 内容匹配多节点或嵌套列表命中时抛 AmbiguousSelectorError/NestedOnlyMatchError，不静默取第一个
- frontmatter（YAML/TOML）原样保留，不进入树与选择器
- single-machine advisory file lock（proper-lockfile）支持并发写入

## 适用场景

- 让 AI agent 编辑 Markdown 文档而不破坏其余格式
- 多个 agent 同时写同一文档时按内容寻址避免错位写入
- 通过 MCP 在 Claude Code/Cursor 等客户端中操作本地 Markdown

## 场景标签

 · 领域:开发者工具/AI agent 基础设施

## 证据(README 行号)

> L9: Give AI agents a reliable way to work with the structure of your documents, without brittle string manipulation.
> L161: nodiom-mcp exposes these operations as MCP tools (`nodiom_tree`, `nodiom_read`, `nodiom_read_list`, `nodiom_query`
> L17: |**The library** (this repo)|Structural read/write for Markdown in Node.js, on files or strings|`npm install @synex

## 星数曲线

```mermaid
xychart-beta
    title "Synexiom-Labs/nodiom 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-23 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `3be9da560667` · [字段定义](../../DATASET.md)*
