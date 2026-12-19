# QuoteMem/QuoteMem

⭐ 29 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/QuoteMem/QuoteMem) · [官网](https://quotemem.github.io/QuoteMem/) · 个人维护

**为 AI agent 提供保留原文引用的可审计长期记忆服务**

一个本地运行的长期记忆服务：每个记忆条目绑定原文的字节区间引用，更新时保留旧版本并标记 past；遗忘请求会从读取中隐去相关内容、写入墓碑并对后续新增事实做校验，防止被遗忘的事实重新写入。写入流程包括模型提取事实、程序校验引用与时间、按向量相似度与 BM25 检索待比较记忆、评审模型裁决更新。数据存于两个 SQLite 文件，支持 HTTP API 与 MCP 访问，多个用户的数据相互隔离。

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

- 每条记忆绑定字节区间的原文引用，可回溯出处
- 更新保留旧版本（past 状态）并建立版本链接
- 遗忘机制：隐去原文、写墓碑、拦截后续重写
- 检索采用向量相似度与 BM25 双重排序

## 适用场景

- 为多个 AI 编码助手共享同一份本地长期记忆
- 需要记忆变更历史可审计可回放的 agent 应用
- 要求用户请求遗忘后事实确实不再出现的使用场景

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: QuoteMem is a long-term memory service for AI agents that keeps the exact words behind every memory.
> L25: QuoteMem is one local service with one data folder. Every tool and every

## 星数曲线

```mermaid
xychart-beta
    title "QuoteMem/QuoteMem 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-13", "2026-12-16", "2026-12-19"]
    y-axis "stars" 15 --> 33
    line [16, 24, 31, 32, 29, 29]
```

2026-12-03 16 → 2026-12-19 29（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `72b4ff0356a8` · [字段定义](../../DATASET.md)*
