# NightFrost42/dsh-compaction-weave

⭐ 145 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/NightFrost42/dsh-compaction-weave) · [官网](https://www.npmjs.com/package/dsh-compaction-weave) · 个人维护 · 中文 README

**DeepSeek Harness 的上下文压缩插件：长对话保留要求延续工作**

面向 DeepSeek Harness（DSH）宿主的插件，在对话接近上下文阈值、闲置超时或手动 /compact 时执行分层压缩：先用零 LLM 调用的 Stage-1 折叠旧工具输出，必要时生成 v2 四节检查点摘要，并用确定性审计红线拦截遗漏约束的摘要；被替换的原始消息写入本地 zstd 归档，可通过 history_search（BM25F）与 history_read 回查。要求 Node.js 24.9+ 与 DSH >=0.2.2-rc.1，禁止与其他压缩插件混用。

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

- 滞回分层压缩：Stage-1 零 LLM 折叠 + jit 预热 + v2 四节检查点
- A1 确定性审计拦截遗漏要求的摘要，瞬时 Pin 兜底
- 原始消息写入 zstd 归档，支持 BM25F 批量搜索与时间序回查
- 断点续传压缩、/compact 命令族与可视化设置页

## 适用场景

- 长对话中控制上下文体积并保留有效约束
- 需要回查早期报错、路径或代码细节时检索归档原文
- 对压缩质量与成本做基准评测复现

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: 面向 DeepSeek Harness 的上下文压缩插件，让长对话带着明确的目标、有效约束和下一步继续推进。
> L50: 支持 **DeepSeek Harness `>=0.2.2-rc.1 <1.0.0-0`**（已通过多版本真实宿主兼容与桌面端 RPC 校验，需要 **Node.js 24.9+**）。正式版已发布至 **npm（`latest

## 星数曲线

```mermaid
xychart-beta
    title "NightFrost42/dsh-compaction-weave 星数(近 19 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 12 --> 152
    line [23, 56, 63, 72, 73, 77, 80, 79, 81, 83, 86, 99, 109, 118, 122, 131, 134, 137, 141]
```

2026-11-22 23 → 2026-12-16 141（+118）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `390a9c3562e5` · [字段定义](../../DATASET.md)*
