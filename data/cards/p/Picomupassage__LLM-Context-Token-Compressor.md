# Picomupassage/LLM-Context-Token-Compressor

⭐ 98 · 推送 2026-12-18 · [GitHub](https://github.com/Picomupassage/LLM-Context-Token-Compressor) · 个人维护

**为 AI 编码代理压缩上下文 token 的本地 SQLite 插件**

一个运行于本地的 SQLite 压缩插件，在将上下文、代码片段与会话历史发送给 AI 编码代理前进行剪枝与压缩，目标是降低付费 LLM API 的 token 消耗、保持在速率限制内并缩短响应时间。数据与上下文存储在本地机器上的轻量级 SQLite 数据库中，开箱默认配置，以即插型插件形式与常见 AI 编码助手配合使用。README 通过 Releases 页面提供下载，并提供 7 天免费 key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 SQLite 存储上下文，数据保留在本地机器
- 发送前对冗余上下文、代码片段与会话历史进行剪枝压缩
- 即插型插件，零配置开箱即用
- 通过 Releases 页面分发并附带 7 天免费 key

## 适用场景

- 降低调用付费 LLM API 的 token 开销
- 长会话编码代理保持在速率限制内
- 压缩上下文以缩短代理响应时间

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: **LLM-Context-Token-Compressor** is a powerful local SQLite-based compression plugin designed to significantly redu
> L16: - **Smart Token Reduction:** Intelligently prunes and compresses redundant context, code snippets, and conversation
> L18: - **Seamless Integration:** Works smoothly with popular AI coding assistants and workflows as a drop-in plugin.


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `4f19e13d031a` · [字段定义](../../DATASET.md)*
