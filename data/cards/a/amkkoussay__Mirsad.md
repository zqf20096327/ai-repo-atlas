# amkkoussay/Mirsad

⭐ 29 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/amkkoussay/Mirsad) · 个人维护

**给多 AI agent 提供共享持久记忆的 MCP 服务器**

基于 MCP 协议的共享记忆服务器：单个本地 SQLite 文件存储双时态事实与决策记录（含理由、证据、被否方案、结果），19 个 MCP 工具供 Claude、ChatGPT 等任意 MCP 客户端读写。多 agent 写入冲突时排队等待所有者裁决，机器版本不因后到而胜出；写入路径无 LLM，为确定性代码；带实时图谱查看页与 Markdown 导出。安装走 PyPI，支持 stdio 与 HTTP 两种传输。README 建议单 agent 单仓库场景无需使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双时态事实：失效不删除，可查询过去某时点为真的值
- 决策作为一等单元，含理由/证据/被否方案/结果与 supersedes 链
- 跨 agent 冲突队列，由所有者裁决而非自动覆盖
- 写入路径零 LLM、零 API key、单 SQLite 文件

## 适用场景

- 多个 agent 或 MCP 客户端协作同一项目时共享事实与决策
- 聊天中做出的决定需要落到可追溯的项目记忆里
- 长期项目中避免各会话反复重新决定已定事项
- 需要审计谁写入事实、决策依据是什么的团队

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L25: **MIRSAD** is a shared memory server for AI agents over MCP: one local
> L91: Install from PyPI: `pip install mirsad-mcp` — then point your MCP client
> L190:     A["AI agents<br/>Claude - ChatGPT - any MCP client"] -->|"remember_fact - record_decision"| S["MIRSAD MCP serv

## 星数曲线

```mermaid
xychart-beta
    title "amkkoussay/Mirsad 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-12-21 29 → 2026-12-22 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `cc14063f9232` · [字段定义](../../DATASET.md)*
