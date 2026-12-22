# kitfunso/hippo-memory

⭐ 809 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/kitfunso/hippo-memory) · [官网](https://hippo-memory.com) · 个人维护

**给多编码 agent 用户：仓库内共享记忆，换 agent 不丢教训**

以 npm 包形式分发的编码 agent 记忆工具：把用户纠正过的规则与教训写入项目内的 .hippo/ 存储（SQLite 加 markdown 镜像），所有接入的 agent 在下次会话前读取同一存储。默认存储路径零模型调用，关键词召回无需网络；可选本地 Transformers.js 嵌入器做语义召回。提供 hooks、插件、MCP server（13 个工具）、本地 dashboard 与 CLI；hippo sleep 在设置 API key 时会调用外部模型。个人版 MIT 开源，团队版为商业授权（7 天试用）。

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

- 一次纠正写入 .hippo/ 存储，所有 agent 共读同一记忆
- 默认路径零模型调用，关键词召回无网络依赖
- 支持 Claude Code/Codex/Cursor/Gemini CLI 等 16 种接入方式，含 MCP server
- markdown 镜像可提交审查，记忆可弱化、取代与淡出

## 适用场景

- 在多个编码 agent 之间共享纠正过的规则，切换不重头再来
- 把团队编码规范作为可提交、可评审的记忆文件
- 本地 dashboard 查看与清理各项目的 agent 记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Inspired by the human hippocampus, hippo saves what you teach one coding agent in your repo, and your other agents r
> L168: |Any MCP client|`hippo mcp`, 13 tools|

## 星数曲线

```mermaid
xychart-beta
    title "kitfunso/hippo-memory 星数(近 13 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-22"]
    y-axis "stars" 792 --> 810
    line [794, 793, 795, 796, 799, 801, 802, 803, 805, 807, 808, 809, 809]
```

2026-11-23 794 → 2026-12-22 809（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `269339991a3c` · [字段定义](../../DATASET.md)*
