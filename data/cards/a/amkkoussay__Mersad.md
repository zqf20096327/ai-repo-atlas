# amkkoussay/Mersad

⭐ 28 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/amkkoussay/Mersad) · 个人维护

**给多个 AI agent 提供共享持久记忆的 MCP 服务器**

基于 MCP 的本地共享记忆服务器，供 Claude、ChatGPT 及任意 MCP 客户端共同读写。存储双时态事实（更新作废不删除）、以决策为单位记录理由/证据/结果，跨 agent 冲突进入队列由所有者裁决。写入路径零 LLM 调用、零 API key，单 SQLite 文件存储，附本地实时图谱页面查看记忆网络。提供 19 个 MCP 工具，支持 stdio 与 HTTP 两种传输方式，可经 Termux 在手机上运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双时态事实：更新只作废不删除，可查询任一时间点的状态
- 决策作为一等单元存储理由、证据、被否方案与结果，支持 why 查询
- 跨 agent 冲突队列，仅所有者可裁决，无静默覆盖
- 写入路径零 LLM、单 SQLite 文件，无外部服务与 API key

## 适用场景

- 多个 agent/客户端协作同一项目时共享决策与事实
- 聊天中做出的决定需要沉淀到可追溯的项目记忆
- 需要审计谁写入事实、何时为真、决策缘由的场景

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L23: > **MIRSAD** is a shared, living memory hub for AI agents — one local
> L70: MIRSAD is a **shared memory server for AI agents**, built on the
> L111: Install from PyPI: `pip install mirsad-mcp` — then point your MCP client

## 星数曲线

```mermaid
xychart-beta
    title "amkkoussay/Mersad 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 12 --> 29
    line [13, 16, 20, 21, 25, 27, 28]
```

2026-11-22 13 → 2026-12-21 28（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d2119c8f5264` · [字段定义](../../DATASET.md)*
