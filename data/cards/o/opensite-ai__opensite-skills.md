# opensite-ai/opensite-skills

⭐ 15 · Python · 推送 2026-12-03 · [GitHub](https://github.com/opensite-ai/opensite-skills) · [官网](https://opensite.ai) · 组织维护

**为多平台 AI 编程 agent 提供同步技能库与持久记忆**

以单一 git 仓库作为 AI 编程 agent 技能的唯一来源：内置 setup.sh 检测已安装平台并用符号链接接入 Claude Code、Codex、Cursor、Copilot、Goose 等约 10 个本地平台，另提供 Perplexity 与 Claude Desktop 的云上传脚本，更新一次全平台可见。技能遵循 Agent Skills 开放标准，内容覆盖前端设计、Rust/Rails 后端、AI/RAG 流水线、数据库性能与 AWS 官方技能集。附带四个 memory 技能实现基于本地文件系统的跨会话持久记忆（情景/语义/程序/工作四层存储），以及基于 SQLite FTS5 与 BM25 的上下文管理技能。仅需 Python 3.8+，无外部服务依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- setup.sh 通过符号链接将技能目录同步到约 10 个 agent 平台，无需复制文件
- 四个 memory 技能提供跨会话持久记忆，含相似度去重与定期整合
- 上下文管理技能用 SQLite FTS5 索引与 BM25 搜索压缩大体积工具输出
- 遵循 Agent Skills 开放标准，技能数据只存本地并通过 .gitignore 排除

## 适用场景

- 在 Claude Code、Codex、Cursor 等多个 agent 间保持技能一致更新
- 让 AI 编程助手在多次会话间保留项目记忆与决策记录
- 无 hook 机制的 agent（如 Cursor、Copilot）中压缩与检索大型工具输出

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: These skills follow the Agent Skills open standard and are compatible with:
> L65: This repo ships four skills that give any AI engine **persistent memory across sessions** using only the local file
> L26: > **Shared global default — `~/.agents/skills/`.** This is the emerging cross-agent "master"

## 星数曲线

```mermaid
xychart-beta
    title "opensite-ai/opensite-skills 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-01 15 → 2026-12-31 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `878d30780101` · [字段定义](../../DATASET.md)*
