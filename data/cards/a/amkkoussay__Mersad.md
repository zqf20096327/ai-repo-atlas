# amkkoussay/Mersad

⭐ 25 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/amkkoussay/Mersad) · 个人维护

**给多个 AI agent 提供共享记忆的本地 MCP 服务器**

基于时序知识图谱的 MCP 记忆服务器，供 Claude、ChatGPT 及任意 MCP 客户端共同读写。事实带双时间轴（有效时间+记录时间），更新只失效不删除；决策作为一等单元存储理由、证据与结果，可用 why 查询追溯；跨 agent 冲突排队等待所有者裁决，机器版本不自动胜出。写入路径零 LLM 调用、零 API key，数据存于单个 SQLite 文件，附带本地实时图谱页面。面向需要多助手共享记忆并保留审计线索的用户。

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

- 双时间轴事实：失效不删除，可查询历史真值
- 决策一等单元：理由、证据、被否方案、结果与 supersede 链
- 跨 agent 冲突队列，所有者裁决，机器版本不自动胜出
- 写入路径零 LLM、零 API key，单 SQLite 文件可运行于手机 Termux

## 适用场景

- 让 Claude 与 ChatGPT 共享同一份项目记忆
- 记录并追溯团队与助手协作中的决策及其理由
- 多 agent 写入同一知识库时由人工裁决事实冲突
- 在低资源设备上本地运行 agent 记忆服务

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L43: MIRSAD is a **shared memory server for AI agents**, built on the
> L84: Install from PyPI: `pip install mirsad-mcp` — then point your MCP client
> L77: - **Zero LLM in the write path** — deterministic storage on a single

## 星数曲线

```mermaid
xychart-beta
    title "amkkoussay/Mersad 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 12 --> 26
    line [13, 16, 20, 21, 25, 25]
```

2026-11-20 13 → 2026-12-19 25（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f912ec775100` · [字段定义](../../DATASET.md)*
