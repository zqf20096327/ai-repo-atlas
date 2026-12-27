# sebion7125/pi-protokoll

⭐ 17 · TypeScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/sebion7125/pi-protokoll) · [官网](https://pi.dev/packages/pi-protokoll) · 个人维护

**Pi coding agent 扩展：用本地模型做快速上下文压缩**

面向 Pi coding agent 的扩展，解决本地模型长时间会话中内置压缩慢的问题：每轮回答结束后模型写一份结构化协议块，压缩时由代码从协议组装分层摘要（逐字层/detail 层/status 层），模型只重写很短的工作状态部分。附带 protocol_read/search/turn 三个回查工具，可在会话中开启/关闭且保持前缀缓存有效。实测于本地 OpenAI 兼容服务器上的 Qwen 模型。要求 Pi ≥ 1.1，其他 provider 未经测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每轮结束写协议块，压缩时由代码组装分层摘要，避免整段历史重读重总结
- 实测一次会话中 22 次压缩，每次约 213,000→35,000 tokens 约 30 秒
- protocol_read/protocol_search/protocol_turn 工具可回查早期轮次
- /protokoll off/on 切换保持系统提示与工具表字节一致以保留前缀缓存

## 适用场景

- 本地小模型上跑超长 coding agent 会话
- 压缩耗时过长导致会话等待时减少停顿
- 需要回查会话早期轮次的决定与文件改动

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A Pi extension that makes very long sessions possible with local models:
> L13: Pi's built-in compaction sends the old history to the model and waits while it writes a

## 星数曲线

```mermaid
xychart-beta
    title "sebion7125/pi-protokoll 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-27"]
    y-axis "stars" 8 --> 18
    line [9, 11, 14, 15, 16, 17, 17]
```

2026-11-28 9 → 2026-12-27 17（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `b76113581149` · [字段定义](../../DATASET.md)*
