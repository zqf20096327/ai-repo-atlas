# nonconvex-tech/agent-claim-network

⭐ 44 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/nonconvex-tech/agent-claim-network) · [官网](https://nonconvex-tech.github.io/agent-claim-network/) · 组织维护

**面向终端用户的 AI 助手，支持知识共享与分歧裁决**

ACN 是一个 Rust 编写的终端 AI 助手（TUI）：单人用自然语言执行查资料、改文件、跑命令、读图片/PDF 等任务；会话压缩或结束时自动把可用结论沉淀为带 holder、scope、置信度和证据摘要的 Claim。多人各自部署 ACN 并接入 Router/Maintainer 团队服务后，Claim 可跨 Agent 检索、引用，冲突记录为 Dispute，由 Maintainer 自动分析裁决或交人工处理。私有 Memory 不上传团队。通过 Homebrew 或 cargo 源码安装，支持 macOS 与 x86_64 GNU/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话结束自动复盘生成带适用范围与证据的 Claim
- 团队模式下 Claim 可检索、引用，冲突走 Dispute 裁决流程
- 支持 MCP（stdio / Streamable HTTP）与 Skill 显式注入
- 主对话支持 Anthropic Messages 与 OpenAI-compatible 协议

## 适用场景

- 在终端用自然语言完成查资料、改文件、跑命令的日常任务
- 团队成员间共享可检索、可追溯的工作判断
- 通过 Maintainer 自动裁决或人工处理团队知识分歧

## 场景标签

`AI 助手` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3:  跑在终端里的通用领域 AI 助手。
> L32: 执行 `acn`，用自然语言交代任务：查资料、改文件、跑命令、看图片和 PDF、接外部工具。命令在你本机执行，改动会以 diff 显示。这一层和常见的终端 coding agent 同类，但不限于写代码，而是一个通用助手。
> L34: 另外一层是 Claim。压缩上下文或结束会话时，ACN 会复盘本轮里站得住、以后还用得上的结论，落成一条带适用范围和依据的判断。一个人用时，下次少重复问；多人把各自的 ACN 接入同一套团队服务后，这些判断可以互相看见、引用和质疑

## 星数曲线

```mermaid
xychart-beta
    title "nonconvex-tech/agent-claim-network 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-11"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2026-12-06 44 → 2026-12-11 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `dce00d479d9d` · [字段定义](../../DATASET.md)*
