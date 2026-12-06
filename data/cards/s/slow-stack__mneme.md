# slow-stack/mneme

⭐ 270 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/slow-stack/mneme) · [官网](https://www.npmjs.com/package/@modusensus/dsh-mneme) · 组织维护 · 中文 README

**给 AI agent 跨会话长期记忆：本机存储、空闲巩固、按需注入**

dsh-mneme 是 DeepSeek Harness 的长期记忆插件：对话结束自动蒸馏事实、偏好与决定写入本机 SQLite 与十份 Markdown 镜像；空闲时 autoDream 合并重复、压缩陈旧、归档过期；召回时按热度、近因、重要度排序注入上下文；冲突记忆冻结交用户裁决。也可经零依赖 stdio MCP server 接入 Claude Code / Cursor / Codex 等客户端。要求 Node 24+ 与 DSH 0.1.x/0.2.x；巩固与摘要默认走宿主模型，无私有格式与遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话结束自动蒸馏记忆，存本机 SQLite + 可手改 Markdown 镜像
- autoDream 空闲巩固：合并、压缩、归档，附可复现回放的整理账目
- 四路并行召回融合排序注入上下文；冲突记忆冻结交用户选择
- 零依赖 stdio MCP server（独立包 mneme-memory），六种接入方式含 HTTP API 与独立 daemon

## 适用场景

- 让 AI 助手在新会话记住项目背景、偏好与既定决定
- 多个 agent/工作区按作用域隔离各自的记忆库
- 换用本地模型后让语义检索与巩固完全离线运行

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  DeepSeek Harness 的跨会话长期记忆
> L25: **dsh-mneme** 给 DeepSeek Harness 一份跨会话的记忆：对话结束，值得留下的部分自动蒸馏进本机；下次开口，相关的几条自己浮上来。记忆不是锁在向量库里的一堆浮点数——它落在本机的一份 SQLite，旁边配
> L87: |**MCP**|一个零依赖 stdio server（独立包 `mneme-memory`）；Claude Code / Cursor / Codex / OpenCode 等任何 MCP 客户端都能挂上六个记忆工具|

## 星数曲线

```mermaid
xychart-beta
    title "slow-stack/mneme 星数(近 24 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06"]
    y-axis "stars" 168 --> 279
    line [177, 217, 219, 221, 223, 224, 231, 234, 235, 237, 240, 242, 246, 250, 254, 255, 258, 261, 263, 264, 265, 267, 268, 270]
```

2026-11-06 177 → 2026-12-06 270（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e5ce5893b11d` · [字段定义](../../DATASET.md)*
