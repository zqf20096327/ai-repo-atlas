# NightFrost42/dsh-compaction-weave

⭐ 109 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/NightFrost42/dsh-compaction-weave) · [官网](https://www.npmjs.com/package/dsh-compaction-weave) · 个人维护 · 中文 README

**给 DeepSeek Harness 长对话做缓存友好上下文压缩的插件**

面向 DeepSeek Harness（DSH）的上下文压缩插件，接管会话历史压缩：滞回分层策略先用零 LLM 调用折叠旧工具输出，高水位时经 jit 预热或编译 v2 四节检查点生成摘要，配合 A1 确定性审计红线拦截有效要求丢失，原始消息完整写入本地 zstd 归档，支持 BM25F 批量检索与时间序精准回查。通过 npm 或离线 tgz 安装，需 DSH >=0.2.2-rc.1 且 Node.js 24.9+；README 声明严禁与其他压缩插件混用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 滞回 Stage-1 零 LLM 折叠 + jit 步末预热 + v2 四节检查点分层压缩
- A1 确定性审计红线拦截要求丢失，瞬时 Pin 兜底
- 被替换原文写入 zstd 归档，支持 history_search BM25F 与 chronological 时间序回查
- 断点持久化续传与 billion-context 折叠块迁移转换

## 适用场景

- DSH 长会话接近上下文阈值时自动压缩并保留有效约束
- 需要回查早期报错、路径或代码细节时检索本地归档
- 从 billion-context 折叠块迁移到 Weave 并保留完整备份

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: 面向 DeepSeek Harness 的上下文压缩插件，让长对话带着明确的目标、有效约束和下一步继续推进。
> L50: 支持 **DeepSeek Harness `>=0.2.2-rc.1 <1.0.0-0`**（已通过多版本真实宿主兼容与桌面端 RPC 校验，需要 **Node.js 24.9+**）。正式版已发布至 **npm（`latest
> L45: > - **单一压缩方案原则**：本插件仅设计用于独立接管 `@deepseek-ai/dsh-compaction-basic`，**严禁**与任何其他上下文压缩插件或本地压缩代理（如 `billion-context`、开启压

## 星数曲线

```mermaid
xychart-beta
    title "NightFrost42/dsh-compaction-weave 星数(近 13 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 16 --> 106
    line [23, 56, 63, 72, 73, 77, 80, 79, 81, 83, 86, 99, 99]
```

2026-11-22 23 → 2026-12-08 99（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `b2b8d2c2cfd4` · [字段定义](../../DATASET.md)*
