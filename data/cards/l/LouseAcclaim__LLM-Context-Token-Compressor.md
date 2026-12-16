# LouseAcclaim/LLM-Context-Token-Compressor

⭐ 60 · 推送 2026-12-11 · [GitHub](https://github.com/LouseAcclaim/LLM-Context-Token-Compressor) · 个人维护

**本地 SQLite 上下文压缩插件：降低 AI 编码代理的 token 消耗**

面向 AI 编码代理的本地上下文压缩插件：在将上下文发送给大模型之前，在本地通过 SQLite 管理并压缩历史上下文，总结与剪除冗余数据，从而减少 token 用量、降低 API 开销与延迟，并缓解上下文窗口限制。处理全程在本机完成，代码上下文不经外发。通过 GitHub Releases 下载发布版本，以插件形式接入现有 agent 工作流。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于本地 SQLite 的上下文管理与压缩历史存储
- 总结与剪除冗余数据以减少 agent token 消耗
- 本地处理，代码上下文保持私密
- 通过 GitHub Releases 分发安装包

## 适用场景

- 降低 AI 编码代理的 API token 成本
- 在严格上下文窗口限制下维持更长的编码会话
- 在不外发代码上下文的前提下压缩上下文

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: **LLM-Context-Token-Compressor** is a powerful local SQLite-based compression plugin designed to significantly redu
> L17: - **Seamless Integration:** Designed to plug directly into your existing AI agent workflows with minimal configurat

## 星数曲线

```mermaid
xychart-beta
    title "LouseAcclaim/LLM-Context-Token-Compressor 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-16"]
    y-axis "stars" 59 --> 66
    line [65, 64, 60]
```

2026-12-13 65 → 2026-12-16 60（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `b53b53746847` · [字段定义](../../DATASET.md)*
