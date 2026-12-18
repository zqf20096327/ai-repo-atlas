# NightFrost42/dsh-compaction-weave

⭐ 151 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/NightFrost42/dsh-compaction-weave) · [官网](https://www.npmjs.com/package/dsh-compaction-weave) · 个人维护 · 中文 README

**为 DeepSeek Harness 长对话提供上下文压缩与历史回查的插件**

DeepSeek Harness（DSH）的上下文压缩插件：在上下文接近阈值、闲置超时或手动 /compact 时，先以零模型调用的 Stage-1 折叠旧工具输出，再经 v2 四节检查点编译、A1 确定性审计与 zstd 归档完成历史替换；被压缩原文完整存本地，可通过 history_search（BM25F、时间序分层）等工具回查。要求宿主 DSH >=0.2.2-rc.1 且 Node.js 24.9+；仅设计为独立接管官方 dsh-compaction-basic，禁止与其他压缩插件混用。通过 npm 或离线 tgz 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 滞回分层压缩：Stage-1 零 LLM 折叠 + jit 预热 + checkpoint-compile 四节检查点
- 本地 zstd 归档支持 history_list/search/read 精准回查原始消息与附件
- A1 确定性审计红线拦截遗漏有效要求的摘要，并支持瞬时 Pin 兜底
- 断点持久化续传与 billion-context 兼容迁移（/compact migrate）

## 适用场景

- 长会话中自动压缩上下文，为输入腾出空间
- 回查早期对话中的报错、路径或代码细节
- 从其他压缩插件迁移历史会话到 Weave

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: 面向 DeepSeek Harness 的上下文压缩插件，让长对话带着明确的目标、有效约束和下一步继续推进。
> L29: 长对话会逐步积累工具输出、日志、旧方案和重复讨论。在 `v0.8.22` 默认配置下，DSH Compaction Weave 采用**滞回分层整理策略**——先在 Stage-1 无需调用模型即可折叠旧的大体积工具输出、只读命令
> L50: 支持 **DeepSeek Harness `>=0.2.2-rc.1 <1.0.0-0`**（已通过多版本真实宿主兼容与桌面端 RPC 校验，需要 **Node.js 24.9+**）。正式版已发布至 **npm（`latest

## 星数曲线

```mermaid
xychart-beta
    title "NightFrost42/dsh-compaction-weave 星数(近 21 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 11 --> 160
    line [23, 56, 63, 72, 73, 77, 80, 79, 81, 83, 86, 99, 109, 118, 122, 131, 134, 137, 141, 145, 148]
```

2026-11-22 23 → 2026-12-18 148（+125）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `0ffa4316c4c4` · [字段定义](../../DATASET.md)*
