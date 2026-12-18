# NightFrost42/dsh-compaction-weave

⭐ 148 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/NightFrost42/dsh-compaction-weave) · [官网](https://www.npmjs.com/package/dsh-compaction-weave) · 个人维护 · 中文 README

**DeepSeek Harness 的长对话上下文压缩插件**

作为 DeepSeek Harness（DSH）的插件运行，在上下文接近窗口阈值、闲置超时或手动触发 /compact 时执行分层压缩：先做零模型调用的折叠减重，再编译 v2 四节检查点，配套确定性审计拦截要求遗漏，并把被替换的原始消息写入本地 zstd 归档，提供 history_list/search/read 工具按需回查。支持跟随会话模型或指定摘要模型、断点续传、/compact migrate 从旧压缩方案迁移。要求 DSH >=0.2.2-rc.1 且 Node.js 24.9+，仅可独立启用、不与其他压缩插件混用。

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

- 滞回分层压缩：Stage-1 零 LLM 调用折叠旧工具输出，必要时生成 v2 四节检查点
- A1 确定性审计红线拦截要求遗漏，被替换原文完整写入本地 zstd 归档
- history_search 支持 BM25F 批量查询与 chronological 时间序分层检索回查原文
- 支持断点持久化续传、/compact migrate 会话迁移与 3 档热保存设置预设

## 适用场景

- 长对话 agent 会话接近上下文窗口上限时自动压缩并保留约束
- 需要回查已被压缩掉的早期报错、路径或代码细节
- 从 dsh-basic 或 billion-context 等旧压缩方案迁移历史会话

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: 面向 DeepSeek Harness 的上下文压缩插件，让长对话带着明确的目标、有效约束和下一步继续推进。
> L29: 长对话会逐步积累工具输出、日志、旧方案和重复讨论。在 `v0.8.20` 默认配置下，DSH Compaction Weave 采用**滞回分层整理策略**——先在 Stage-1 无需调用模型即可折叠旧的大体积工具输出、只读命令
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `7c5abba4f5c8` · [字段定义](../../DATASET.md)*
