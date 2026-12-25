# alexmond/jvmlens

⭐ 11 · Java · Apache-2.0 · 推送 2026-11-25 · [GitHub](https://github.com/alexmond/jvmlens) · [官网](https://www.alexmond.org/jvmlens/current/) · 个人维护

**把 JFR 记录转为 LLM 可用的 JVM 热点摘要的分析器**

读取 JVM Flight Recorder 记录，输出数百 token 的热点路径与分配摘要（带源码归因），供 AI 编码代理直接消费；对比原始 jfr print 数十万 token 的转储可压缩至约 1 KB。提供 CLI、进程内 -javaagent、stdio MCP server、JMH profiler 插件四种形态，捕获 CPU/内存/等待之外的 I/O、虚拟线程固定、死锁、SQL、HTTP 等维度，支持基线 diff、CI 回归门控与运行时控制。运行需 Java 17+，库发布于 Maven Central，CLI 为可下载 jar。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JFR 记录压缩为约 250 token 的 source-attributed 摘要（markdown/JSON/LLM-prompt）
- stdio MCP server 按维度提供 scoped tools，仅服务数据
- 基线 diff、CI 断言门控（--assert 非零退出）、token 预算控制（--top-k/--max-tokens）
- 进程内 agent 捕获 SQL/HTTP/messaging/cache/Micrometer 与变量快照

## 适用场景

- 让 AI 编码代理读取性能诊断并直接给出修复建议
- 在 CI 中用 --assert 门控分配率/GC 回归
- 用 -prof 插件在一条 JMH 命令内得到 A/B 显著性判定
- 通过 watch 模式按 GC/CPU 阈值触发 dump

## 场景标签

 · 领域:开发者工具/JVM 性能分析

## 证据(README 行号)

> L10: Turn JVM runtime evidence into a compact, **LLM-ready** diagnosis.
> L31: window. jvmlens reads a JFR recording and emits a few hundred tokens of ranked,
> L56: |`mcp`|Stdio MCP server — scoped tools per dimension; reachable over `ssh`. Serves data only.|

## 星数曲线

```mermaid
xychart-beta
    title "alexmond/jvmlens 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-24 11 → 2026-12-25 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b16b432db7d4` · [字段定义](../../DATASET.md)*
