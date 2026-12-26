# runtypelabs/rsim

⭐ 10 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/runtypelabs/rsim) · [官网](https://runtype.com) · 组织维护

**AI agent 变更测试的 CLI：录制回放上下文并做统计发布门禁**

Rust 编写的本地 CLI，通过 MITM 代理拦截或伪造 agent 与 LLM 提供方的交互，或回放生产 trace，用于在已有生产 agent 上迭代 prompt、工具定义、guardrails 等并测量影响。提供 run/diff/regrade/fork/step-replay/diagnose/proxy/import/guards 等命令，输出 JSON/JSONL/HTML 报告与 CI 退出码，含分层检查、缓存感知调度与配对统计发布门禁。安装途径为 npm、安装脚本或 cargo 源码构建。README 明确其非沙箱、SQLite world 为测试替身等限制。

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

- MITM 代理录制/伪造 OpenAI 与 Anthropic 流量，支持 OTLP trace 导入
- step-replay 与 episode fork：从第 k 轮恢复录制并验证修复
- 分层检查（SQL/工具/正则/exec + LLM rubric）与零重跑 regrade
- 配对 diff、有限样本界与 calibrate 校准的 CI 发布门禁

## 适用场景

- 在 60 个回放会话中捕获 agent 工具调用回归并用 fork 验证修复
- 将 agent 上下文级测试组合进 CI 流水线并按退出码做发布门禁
- 用 diagnose 分解 prompt 各段 token 用量并检查 KV-cache 前缀
- 从生产 trace 转换为草稿 spec 做离线回放测试

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L41: `rsim` connects directly to your agent harness as a MITM proxy interceptor to proxy, capture, or fake interactions 
> L43: Interactions can come from production traces, existing tests, or simulated users, so you can replay turns while cha

## 星数曲线

```mermaid
xychart-beta
    title "runtypelabs/rsim 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-26"]
    y-axis "stars" 6 --> 11
    line [7, 8, 10, 10]
```

2026-12-16 7 → 2026-12-26 10（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `d30c0b639785` · [字段定义](../../DATASET.md)*
