# ikashana/dsh-compaction-ggrc

⭐ 3 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ikashana/dsh-compaction-ggrc) · [官网](https://github.com/ikashana/dsh-compaction-ggrc#readme) · 个人维护 · 中文 README

**DeepSeek Harness 的上下文压缩插件：防死锁且保留 KV 前缀缓存**

面向 DeepSeek Harness（DSH）宿主的零分叉插件包，针对 32K–256K 本地模型长会话场景：在上下文触及上限前通过尾部 <context-gauge> 提示模型批量折叠陈旧片段（context_fold），通过 context_recall 从 DSH 追加式会话日志按 seq/fold-id 无损取回原文；不改写系统提示与 KV 前缀，仅在分区阈值跨越时注入。以 dsh plugin 命令或 Web UI 安装，替代内置 fixed-window compaction，禁用/卸载后完全可逆。README 附带 A/B 基准数据与 10 个不变量测试套件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 尾部稀疏 <context-gauge> 提示 + 单批 context_fold 折叠机制
- context_recall 按引用无损失召回原始日志片段（默认 4,000 字符上限）
- 声明 98.65% 前缀 KV 缓存命中率与 0 次摘要 LLM 调用（自报基准）
- v1.1 新增 <execution-meter> 遥测与防循环/连续失败保护

## 适用场景

- 本地 32K–256K 模型长程 agent 会话频繁超限死锁时替换默认压缩
- 需要保留哈希、行号、错误码等精确原文的场景
- 多工具长任务中降低每步输入 token 消耗

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Gauge-Guided Reversible Compaction (GGRC)** — a zero-fork, prefix-KV-cache-preserving, model-controlled, zero-dead
> L14: dsh plugin --profile web add dsh-compaction-ggrc
> L36: GGRC replaces legacy fixed-window compaction across all mounted DSH presets (`standard`, `ptc`, `cordis`, `minimal`

## 星数曲线

```mermaid
xychart-beta
    title "ikashana/dsh-compaction-ggrc 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `7581d2eb0f51` · [字段定义](../../DATASET.md)*
