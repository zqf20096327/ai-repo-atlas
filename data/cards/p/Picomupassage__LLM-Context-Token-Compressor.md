# Picomupassage/LLM-Context-Token-Compressor

⭐ 98 · 推送 2026-12-18 · [GitHub](https://github.com/Picomupassage/LLM-Context-Token-Compressor) · 个人维护

**为 AI 编码 agent 压缩上下文、降低 token 用量的本地 SQLite 插件**

以本地 SQLite 数据库存储和压缩上下文的插件，在发送给 AI 编码助手前裁剪冗余上下文、代码片段与对话历史，以减少 token 消耗、控制 API 费用与速率限制压力。支持与主流 AI 编码助手以即插方式集成，默认配置开箱可用；数据保留在本地机器。分发方式为从 Releases 下载，README 提供限时免费的许可密钥。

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

- 本地 SQLite 存储上下文，数据留在本机
- 发送前裁剪冗余上下文、代码片段与对话历史
- 以 drop-in 插件形式与 AI 编码助手集成
- 默认配置零设置即可使用

## 适用场景

- 降低调用付费 LLM API 的 token 开销
- 长时间编码会话中保持在速率限制内
- 不想让项目上下文上传到外部服务

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: **LLM-Context-Token-Compressor** is a powerful local SQLite-based compression plugin designed to significantly redu
> L18: - **Smart Token Reduction:** Intelligently prunes and compresses redundant context, code snippets, and conversation
> L20: - **Seamless Integration:** Works smoothly with popular AI coding assistants and workflows as a drop-in plugin.

## 星数曲线

```mermaid
xychart-beta
    title "Picomupassage/LLM-Context-Token-Compressor 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 96 --> 100
    line [97, 98, 99, 98]
```

2026-12-18 97 → 2026-12-21 98（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3803797388c1` · [字段定义](../../DATASET.md)*
