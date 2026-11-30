# promptfoo/promptfoo-action

⭐ 81 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/promptfoo/promptfoo-action) · 组织维护

**在 CI 中对 LLM 提示/Agent/RAG 做评测的 GitHub Action**

Promptfoo 官方 GitHub Action：当受监控的 prompt 相关文件变更时，在 pull request、push、手动触发等事件中运行 Promptfoo 评测，并在 PR 上发布通过/失败计数评论或写入 workflow summary。通过声明式 YAML 配置，提供变更文件筛选（含 file:// 自定义 provider 依赖检测）、磁盘缓存与 actions/cache 配合、repeat 多次运行缓解非确定性输出、pass 阈值门禁等机制。运行依赖 npx 拉取 promptfoo。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PR/push/workflow_dispatch 三类事件触发的提示评测
- 变更文件与 file:// 自定义 provider 依赖检测决定是否跳过评测
- repeat/repeat-min-pass 处理非确定性 LLM 评测结果
- 磁盘缓存配置并支持 actions/cache 持久化

## 适用场景

- PR 中变更 prompt 后自动跑评测并留评论
- 在 CI 中按 pass 阈值阻断质量回退的合并
- 手动触发对指定文件集或与 base 分支的对比评测

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: This GitHub Action uses Promptfoo to evaluate

## 星数曲线

```mermaid
xychart-beta
    title "promptfoo/promptfoo-action 星数(近 5 点)"
    x-axis ["2026-10-28", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-30"]
    y-axis "stars" 76 --> 82
    line [77, 78, 77, 81, 81]
```

2026-10-28 77 → 2026-11-30 81（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `dc1393d20e30` · [字段定义](../../DATASET.md)*
