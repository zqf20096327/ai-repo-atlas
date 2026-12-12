# ricardocabral/icuvisor

⭐ 44 · Go · MIT · 推送 2026-12-07 · [GitHub](https://github.com/ricardocabral/icuvisor) · [官网](https://icuvisor.app/) · 个人维护

**为 intervals.icu 训练数据提供本地 MCP 服务器的 Go 工具**

开源、本地优先的 Model Context Protocol 服务器，以自包含 Go 二进制运行于本机，将 MCP 兼容的 AI 客户端接入用户的 intervals.icu 训练数据，API key 不进入对话上下文。工具集覆盖查看比赛分段、对比训练会话、检查健康状态、日历修改、功率曲线对比、公开训练库搜索等；写操作（如共享文件夹、删除）需单独显式授权。另提供可选的托管连接器以满足需要公网 HTTPS 端点的客户端。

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

- 本地运行的自包含 Go 二进制，API key 不进入对话
- MCP 服务器接入 intervals.icu 训练数据
- 写/删除操作分级授权，元数据修正报告验证结果
- 可选托管连接器提供公网 HTTPS 端点

## 适用场景

- 让 MCP AI 助手查看我的比赛分段和训练会话对比
- 通过 AI 客户端检查健康状态和预览日历改动
- 在本地安全地用 AI 查询训练数据而不暴露 API key

## 场景标签

 · 领域:健身数据/AI 工具集成

## 证据(README 行号)

> L7: > icuvisor is an open-source, local-first Model Context Protocol server for intervals.icu. Run the self-contained bi
> L12: 2. Connect your AI client.

## 星数曲线

```mermaid
xychart-beta
    title "ricardocabral/icuvisor 星数(近 5 点)"
    x-axis ["2026-11-13", "2026-11-23", "2026-12-03", "2026-12-09", "2026-12-12"]
    y-axis "stars" 40 --> 45
    line [41, 42, 43, 44, 44]
```

2026-11-13 41 → 2026-12-12 44（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `ac514063ddc4` · [字段定义](../../DATASET.md)*
