# artemMprokhorov/hippograph-pro

⭐ 25 · Python · NOASSERTION · 推送 2026-11-01 · [GitHub](https://github.com/artemMprokhorov/hippograph-pro) · 个人维护

**自托管的个人 AI agent 图结构关联记忆系统**

为个人 AI agent 提供跨会话记忆的后端：以图结构存储笔记，采用扩散激活检索、情绪加权与时间衰减机制，通过 MCP 接口供 agent 读写。实体抽取与嵌入（GLiNER、BAAI/bge-m3、spaCy）全部本地运行，检索与睡眠期计算零 LLM 调用成本；支持 50+ 语言的语义搜索与混合检索。定位单用户场景，明确排除企业级多租户与通用向量检索；以 Docker 自托管部署，作者标注为研究系统。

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

- 扩散激活 + 情绪加权 + 衰减的图记忆检索，全部本地计算、零 LLM 成本
- 通过 MCP 提供用户自定义记忆保护策略，锚点类别免衰减
- 50+ 语言语义搜索，中文默认安装 jieba 分词
- 睡眠期后台计算：PageRank、衰减、去重、社区聚类、冲突检测

## 适用场景

- 让个人 AI 助手跨会话记住我的偏好、历史与工作习惯
- 为长期运行的 agent 维持一致的身份与关系上下文
- 在更换底层模型后保持 agent 记忆与人格连续

## 场景标签

`Agent 记忆` `知识图谱` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L11: **HippoGraph Pro** is a self-hosted, graph-based associative memory system for personal AI agents — built to give A
> L57: |**LLM cost**|✅ Zero — all local (GLiNER + sentence-transformers)|❌ Requires LLM API calls|
> L133: **Protected memories don't fade.** Anchor categories are exempt from decay entirely. Protection works in three lay

## 星数曲线

```mermaid
xychart-beta
    title "artemMprokhorov/hippograph-pro 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-21 25 → 2026-12-20 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9a88d28bf50b` · [字段定义](../../DATASET.md)*
