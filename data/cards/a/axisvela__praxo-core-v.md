# axisvela/praxo-core-v

⭐ 3 · V · MIT · 推送 2026-12-01 · [GitHub](https://github.com/axisvela/praxo-core-v) · [官网](https://axisvela.github.io/praxo-core/languages/v/) · 组织维护

**V 语言实现的嵌入式 AI agent 框架，含策略、工具与检查点**

PRAXO-CORE 的 V 语言本地实现，提供 agent 循环、上下文压缩、记忆存储、路径策略、检查点白名单与工具调用解析，工具选择、PII 脱敏、结构化输出与调用限制为可选开启。通过 11 组共享一致性向量验证。模型接入覆盖 OpenAI 兼容、Anthropic、Gemini 与 MCP 客户端，其中多数经调用方提供的 transport seam 连接。仓库为镜像，canonical 源在 monorepo；尚未发布包，需从源码构建，README 明确其非托管模型或安全控制器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内建 agent 循环、上下文压缩、记忆存储与检查点白名单
- OpenAI 兼容 / Anthropic / Gemini / MCP 客户端接入（transport seam）
- 通过 11 组共享一致性向量并通过 conformance 测试
- MIT 许可，包含 15 个可运行示例与场景教程

## 适用场景

- 在 V 语言项目中嵌入带策略与人工审批的 agent 运行时
- 需要检查点持久化与会话恢复的多轮 agent 会话
- 通过 MCP 客户端接入工具生态并做策略校验

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: V is a native Core implementation with source tag `v/v0.8.0`. It passes all eleven shared vector groups with `V 0.5.
> L23: - OpenAI-compatible model: native
> L117: PRAXO-CORE is not a hosted model, workflow engine, identity provider, or safety controller. Do not infer exactly-o

## 星数曲线

```mermaid
xychart-beta
    title "axisvela/praxo-core-v 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-04"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-04 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b5246fc7373d` · [字段定义](../../DATASET.md)*
