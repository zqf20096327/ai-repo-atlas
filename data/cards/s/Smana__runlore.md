# Smana/runlore

⭐ 23 · Go · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Smana/runlore) · 个人维护

**给 SRE 团队的开源事件调查 agent，带可积累的知识库**

以单个 Go 二进制在 Kubernetes 集群内运行的 SRE agent：事件触发后读取集群、指标、日志与网络流，生成带置信度的根因结论并发送到 Slack/Matrix。默认只读，唯一写入是通过人工评审的 PR 落入用户自己的 Git 知识库；已合并条目在同类事件复发时走召回路径（reranker + 对抗校验，两次模型调用），未确认则回落到完整调查。条目经确定性 prompt 注入模式筛查，另有可选 kb-steward 技能用于 PR 分诊。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 事件→调查→聊天通知→知识库 PR 的学习闭环，人工合并构建自有知识库
- 召回路径含结构匹配、领先幅度、历史解决率三重门控与对抗校验，失败回落完整调查
- MCP 客户端与服务器双重支持，可将外部 MCP 工具接入调查循环
- 默认只读，仅通过评审 PR 写入 Git

## 适用场景

- Kubernetes 集群告警触发后自动调查根因并推送 Slack
- 把历次事故沉淀为可检索、带溯源的知识库条目
- 通过 MCP 把自有运维工具接入调查流程

## 场景标签

`知识库管理` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18: RunLore is an open-source SRE agent that investigates any incident — *what changed? what's wrong?*
> L88: 3. **Findings land in chat** — ranked root causes with confidence, the evidence trail, and suggested next steps, de
> L177: |**LLM**|Anthropic · Google Gemini · OpenAI-compatible *(vLLM, Ollama, OpenRouter…)*|`model.provider`|

## 星数曲线

```mermaid
xychart-beta
    title "Smana/runlore 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-07", "2026-12-22", "2026-12-26", "2026-12-27"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 23]
```

2026-11-28 20 → 2026-12-27 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9e8f79c44b7b` · [字段定义](../../DATASET.md)*
