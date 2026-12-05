# FTShare-Lab/agent-claim-network

⭐ 44 · Rust · Apache-2.0 · 推送 2026-11-09 · [GitHub](https://github.com/FTShare-Lab/agent-claim-network) · [官网](https://ftshare-lab.github.io/agent-claim-network/) · 组织维护 · 中文 README

**面向终端用户的通用 AI 助手，支持团队间可追溯知识共享**

以 Rust 编写的终端 TUI AI 助手，单人模式下可用自然语言执行查资料、改文件、跑命令、读图片/PDF 等任务，命令在本机执行并以 diff 展示改动。核心机制是 Claim：会话结束或压缩上下文时自动复盘生成本轮结论，附带适用范围、置信度与证据 trace；多人接入 Router 与 Maintainer 团队服务后，各 Agent 的 Claim 可互相检索、引用，冲突时由 Maintainer 自动分析或人工裁决。支持 MCP、Skill、子代理并行，模型侧提供 Anthropic、OpenAI Chat/Responses 三种协议。当前不支持 Windows 与 Linux ARM64。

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

- 会话结束自动复盘生成带 scope、置信度与证据 trace 的 Claim
- 团队模式提供 Router 检索与 Maintainer 争议裁决（自裁决含 manual/shadow/auto 三档）
- 支持 MCP（stdio/Streamable HTTP）、Skill 注入与子代理并行
- 主对话支持 Anthropic Messages、OpenAI Chat Completions 与 Responses 协议

## 适用场景

- 在终端用自然语言完成查资料、改文件、跑命令等日常工作
- 团队成员让各自的 Agent 复用彼此沉淀的可检索判断
- 团队知识出现冲突时通过 Dispute 机制进行自动或人工裁决

## 场景标签

`AI 助手` `多智能体` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L3:  跑在终端里的通用领域 AI 助手。
> L32: 执行 `acn`，用自然语言交代任务：查资料、改文件、跑命令、看图片和 PDF、接外部工具。命令在你本机执行，改动会以 diff 显示。这一层和常见的终端 coding agent 同类，但不限于写代码，而是一个通用助手。

## 星数曲线

```mermaid
xychart-beta
    title "FTShare-Lab/agent-claim-network 星数(近 2 点)"
    x-axis ["2026-11-02", "2026-12-05"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2026-11-02 44 → 2026-12-05 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `beac1a00452e` · [字段定义](../../DATASET.md)*
