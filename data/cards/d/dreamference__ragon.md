# dreamference/ragon

⭐ 43 · Rust · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/dreamference/ragon) · [官网](https://ragon.dreamference.ai) · 组织维护

**本地运行的 AI 编码代理引擎，兼容 Claude 与 Codex 工作流**

一个开源的 Codex fork，在自有硬件上完整运行模型与代理：node 端包含服务器和模型（约 22 GB），客户端可从 Mac、Windows 或 Linux 连接本地网络中的节点。核心机制包括：会话分叉与 JSON-schema 结构化输出、paged KV 支持最多 10 个并发会话、egress 审计命令验证零外连、Night Shift 定时任务、代码索引以及桌面端 diff 审批流。限制：节点需要 64/128 GB 统一内存的特定硬件平台，32 GB 物理内存机器被拒绝；AMD 与 Apple silicon 节点仅支持文本和代码输入；Windows 构建为预览版且未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完全本地运行，无云账户，egress 审计输出零外连
- 支持 DGX Spark、Apple silicon（M5 Max/Pro）与 AMD Ryzen AI Max 四类节点平台
- 提供终端代理、Web UI、桌面应用、手机消息与编辑器扩展五种使用方式
- 4 个并发代理、paged KV 最多 10 会话、Night Shift 定时任务与代码索引

## 适用场景

- 在本地硬件上运行编码代理来修复测试、生成并审查 diff
- 在离线/保密环境中进行 AI 辅助编码，代码不出机器
- 一台高性能节点服务局域网内多台电脑共享本地模型
- 在 VS Code 或 JetBrains 编辑器内直接使用本地代理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: An open-source Codex fork that runs entirely on your DGX Spark, Apple silicon Mac or AMD Ryzen AI Max PC.
> L11: **Ragon runs AI on your own machine, with no cloud account.**
> L50: On a DGX Spark, or a supported AMD Ryzen AI Max machine with Linux, the first command installs the node: the server

## 星数曲线

```mermaid
xychart-beta
    title "dreamference/ragon 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-27", "2027-01-02"]
    y-axis "stars" 40 --> 44
    line [41, 42, 43, 43]
```

2026-12-03 41 → 2027-01-02 43（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 low · 依据 README sha `d9e2216711d9` · [字段定义](../../DATASET.md)*
