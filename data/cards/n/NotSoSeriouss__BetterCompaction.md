# NotSoSeriouss/BetterCompaction

⭐ 12 · TypeScript · MIT · 推送 2026-11-12 · [GitHub](https://github.com/NotSoSeriouss/BetterCompaction) · 个人维护

**为 pi Agent 提供复用 prompt cache 的上下文压缩扩展**

pi 编码代理的扩展，改变上下文压缩方式：不另起一次性总结会话，而是把压缩指令追加到原对话末尾，使前缀与后端已缓存的 KV/prompt cache 字节一致，仅预填充短指令，从而缩短长会话的压缩耗时。支持任意支持前缀缓存的模型与后端；失败时最多重试三次并保存诊断日志，随后回退到 pi 内置压缩。以单文件或 pi 包形式安装，无构建步骤，依赖 pi 0.87.1 以上。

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

- 压缩指令追加为对话末条消息，复用后端前缀/KV cache
- /bc 命令控制启停、总结 thinking 级别与完成报告
- 总结失败最多三次重试，失败输出保存为日志并回退内置压缩
- 无其他依赖、无构建步骤，由 pi 的 jiti 加载器直接加载

## 适用场景

- 本地 llama.cpp 部署下压缩长上下文 Agent 会话太慢时
- 为 pi Agent 会话更换支持前缀缓存的压缩策略
- 排查压缩失败时获取逐次模型输出的诊断日志

## 场景标签

 · 领域:LLM 基础设施/Agent 工具

## 证据(README 行号)

> L3: Context compaction for pi that reuses the backend's prompt
> L45: `session_before_compact` event; pi does the rest with its normal path.
> L49: Better Compaction was developed with **Qwen3.8-27B** in mind (local

## 星数曲线

```mermaid
xychart-beta
    title "NotSoSeriouss/BetterCompaction 星数(近 6 点)"
    x-axis ["2026-10-18", "2026-10-25", "2026-12-21", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 13
    line [5, 4, 10, 11, 12, 12]
```

2026-10-18 5 → 2027-01-02 12（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `73d9742ca151` · [字段定义](../../DATASET.md)*
