# NightFrost42/dsh-compaction-weave

⭐ 157 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/NightFrost42/dsh-compaction-weave) · [官网](https://www.npmjs.com/package/dsh-compaction-weave) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供长对话上下文压缩的插件**

面向 DeepSeek Harness 的上下文压缩插件，在对话接近窗口阈值、闲置超时或手动 /compact 时执行分层压缩：Stage-1 无模型调用折叠旧工具输出，必要时编译 v2 四节检查点并经 A1 确定性审计守住有效约束；被替换的原始消息写入本地 zstd 归档，支持 BM25F 批量检索与时间序回查。通过 npm、插件市场或离线 tgz 安装，要求 DeepSeek Harness 0.2.2-rc.1 以上与 Node.js 24.9+，并声明不可与其他压缩插件混用。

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

- 滞回分层压缩：Stage-1 零 LLM 折叠，不足时编译 v2 四节检查点
- A1 确定性审计拦截遗漏有效要求的摘要，zstd 归档支持 BM25F 与时间序回查
- 支持 /compact 手动触发、断点续传与 /compact migrate 会话迁移
- 提供 balanced / cost-control / fast-long 三档热保存体验预设

## 适用场景

- 长会话 agent 使用中接近上下文窗口时自动压缩腾出输入空间
- 需要回查早期报错、路径或代码细节时从本地归档精准检索
- 从 billion-context 等旧压缩方案迁移历史会话到 Weave

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: 面向 DeepSeek Harness 的上下文压缩插件，让长对话带着明确的目标、有效约束和下一步继续推进。
> L50: 支持 **DeepSeek Harness `>=0.2.2-rc.1 <1.0.0-0`**（已通过多版本真实宿主兼容与桌面端 RPC 校验，需要 **Node.js 24.9+**）。正式版已发布至 **npm（`latest

## 星数曲线

```mermaid
xychart-beta
    title "NightFrost42/dsh-compaction-weave 星数(近 24 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 46 --> 167
    line [56, 63, 72, 73, 77, 80, 79, 81, 83, 86, 99, 109, 118, 122, 131, 134, 137, 141, 145, 148, 151, 154, 155, 157]
```

2026-11-23 56 → 2026-12-22 157（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `2d2a81b03923` · [字段定义](../../DATASET.md)*
