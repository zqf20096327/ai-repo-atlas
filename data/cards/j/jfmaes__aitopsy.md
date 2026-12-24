# jfmaes/aitopsy

⭐ 7 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/jfmaes/aitopsy) · [官网](https://jfmaes.me/blog/aitopsy-your-ai-chat-history-is-a-crime-scene) · 个人维护

**AI 编码 agent 会话记录的本地取证记录器**

本地运行的 AI 编码 agent 会话记录工具：将 agent 的完成声明与真实工具结果比对，标记未经验证的"tests pass"类声明；把 15 种编码 agent 及网页导出格式镜像为 Markdown 与单文件 SQLite/FTS5 遥测库，并通过只读 MCP 提供检索。核心机制包括隐私分级通道（cloud < local_only < private）、open/ 通道固定掩码、对活跃存储只读快照。零第三方运行时依赖，可选 LLM 蒸馏支持本地 OpenAI 兼容服务器或云 API。Python 3.11+，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将完成声明与工具结果比对，输出 confirmed/unresolved 判定
- 镜像 15 种编码 agent 与网页导出格式到 Markdown + SQLite/FTS5
- 只读访问活跃聊天存储，基于 SQLite 在线备份 API 快照
- 隐私分级通道与 API 密钥等敏感信息固定掩码

## 适用场景

- 核查 AI 编码 agent 声称的测试通过是否有真实工具结果支撑
- 跨机器、跨 agent 统一检索本地编码会话历史
- 从会话遥测库用 SQL 切片推理轨迹构建微调语料

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L9: **Local flight recorder and cross-harness transcript mirror for AI coding agents.**
> L10: `aitopsy` checks agent completion claims against real tool results, mirrors 15 coding-agent and web-export formats 

## 星数曲线

```mermaid
xychart-beta
    title "jfmaes/aitopsy 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 2 --> 8
    line [3, 4, 7, 7]
```

2026-12-20 3 → 2026-12-24 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `004e46f46303` · [字段定义](../../DATASET.md)*
