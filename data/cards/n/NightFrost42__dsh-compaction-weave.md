# NightFrost42/dsh-compaction-weave

⭐ 99 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/NightFrost42/dsh-compaction-weave) · [官网](https://www.npmjs.com/package/dsh-compaction-weave) · 个人维护 · 中文 README

**面向 DeepSeek Harness 用户的上下文压缩插件**

作为 DeepSeek Harness 的插件运行，在对话上下文接近阈值、闲置或手动 /compact 时触发分层压缩：先零 LLM 调用折叠旧工具输出，必要时生成四节检查点并填入近期用户原话；内置确定性审计拦截遗漏要求的摘要，原始消息写入本地 zstd 归档，可通过 history_search（BM25F）与 history_read 回查。需宿主 DeepSeek Harness >=0.2.2-rc.1 与 Node.js 24.9+，经 npm 或离线 tgz 安装；声明不可与其他压缩插件混用。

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

- 滞回分层压缩：零调用折叠 + jit 预热 + v2 四节检查点
- A1 确定性审计拦截遗漏有效要求的摘要
- 原始消息写入本地 zstd 归档，支持 BM25F 批量搜索与时间序检索
- 支持断点续传、兼容迁移 billion-context 折叠块

## 适用场景

- 长会话编码任务中释放输入空间同时保留任务要求
- 需要回查早期报错、路径或代码细节时检索本地归档
- 按预算控制摘要并发与模型输出上限

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: 面向 DeepSeek Harness 的上下文压缩插件，让长对话带着明确的目标、有效约束和下一步继续推进。
> L50: 支持 **DeepSeek Harness `>=0.2.2-rc.1 <1.0.0-0`**（已通过多版本真实宿主兼容与桌面端 RPC 校验，需要 **Node.js 24.9+**）。正式版已发布至 **npm（`latest
> L31: - **双工况强悍表现与缓存友好**：极限小窗 `full`（7 臂 / `15` 题库）双模型双夺 **#1 ★ Frontier (质量领先)**——GPT **`100.00%` 零失败**、池化均分 `86.63%` / 

## 星数曲线

```mermaid
xychart-beta
    title "NightFrost42/dsh-compaction-weave 星数(近 12 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 16 --> 106
    line [23, 56, 63, 72, 73, 77, 80, 79, 81, 83, 86, 99]
```

2026-11-22 23 → 2026-12-07 99（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `ccb3ddff5e3f` · [字段定义](../../DATASET.md)*
