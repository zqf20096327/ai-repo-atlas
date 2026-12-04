# dodo-labs-ai/mem-forge

⭐ 106 · Python · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/dodo-labs-ai/mem-forge) · [官网](https://dodolabs.dev/memforge) · 组织维护

**为编码 agent 构建团队记忆层：把文档/工单/聊天变成可引用的事实库**

从 Confluence、Jira、Teams 等来源预先同步内容，由模型将文档转化为带出处的精确事实记忆；每次同步重新检查已变更文档对应的事实，保留、替换或退役，冲突事实会连同标注一起返回。agent 通过 MCP 按关键词或语义搜索记忆，搜索结果不含文档全文，仅在需要时读取原文。开源版 Apache-2.0、单机单用户、仅监听本机，需 Docker Compose 与模型 API key，通过 Claude Code/Codex 插件接入；团队共享版为托管云订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 同步时由模型把来源转写为带条件与例外的精确事实记忆
- 持续检测陈旧事实与文档冲突，冲突时连同标注一并返回
- 每条事实引用原文段落并链接原始页面/工单/文件
- 通过 MCP 提供 agent 搜索接口，结果不占上下文全文

## 适用场景

- 让编码 agent 在改代码前先查团队决策与约定
- 把散落在 wiki、工单、聊天里的知识集中为可搜索记忆
- 文档更新后自动复核并清理过时事实

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L20: - **Turns your team's wiki, tickets and chat into memory your coding agents can
> L34:  their conditions and exceptions. Agents search them over MCP by keyword, and by
> L135: 4. **Recall.** Agents search memory and open its sources over MCP.

## 星数曲线

```mermaid
xychart-beta
    title "dodo-labs-ai/mem-forge 星数(近 10 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-21", "2026-11-23", "2026-11-28", "2026-12-04"]
    y-axis "stars" 3 --> 115
    line [12, 17, 26, 89, 104, 103, 104, 105, 106, 106]
```

2026-10-31 12 → 2026-12-04 106（+94）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `ea3a7fc03f45` · [字段定义](../../DATASET.md)*
