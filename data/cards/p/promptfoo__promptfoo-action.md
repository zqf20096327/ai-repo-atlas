# promptfoo/promptfoo-action

⭐ 94 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/promptfoo/promptfoo-action) · 组织维护

**在 CI 中对提示、Agent、RAG 做评测的 GitHub Action**

基于 Promptfoo 的 GitHub Action：当受监控的提示或依赖文件变更时，在 pull_request/push/workflow_dispatch 事件中运行评测，PR 上发布含通过/失败计数的评论并可分享网页查看器。支持通过 globs 匹配变更提示文件、磁盘缓存与 actions/cache 持久化、repeat/repeat-min-pass 应对非确定性输出、fail-on-threshold 套件级门槛，以及 file:// 自定义 provider 依赖检测。运行需通过 npx 获取 promptfoo，API key 经 action 输入或环境变量传入。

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

- PR/push/workflow_dispatch 三类事件触发，PR 评论输出通过/失败计数
- 12 种模型服务 API key 的 action 输入与 .env 文件加载，日志中掩码凭证
- repeat 与 repeat-min-pass 处理非确定性评测，配合 fail-on-threshold 套件门槛
- file:// 自定义 provider 与通配符依赖检测，决定是否跳过评测

## 适用场景

- 提示或 RAG 配置变更时在 PR 中自动跑评测并评论结果
- 用 repeat + 阈值在 CI 中做回归门禁
- 缓存评测结果降低重复 API 调用成本

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: # GitHub Action for LLM Prompt Evaluation
> L3: This GitHub Action uses Promptfoo to evaluate
> L45: |`promptfoo-version`|Version or dist-tag used by `npx promptfoo@<version>`. Defaults to `latest`.|No|

## 星数曲线

```mermaid
xychart-beta
    title "promptfoo/promptfoo-action 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 83 --> 95
    line [84, 85, 86, 87, 88, 89, 90, 91, 92, 94, 94]
```

2026-12-04 84 → 2027-01-02 94（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `54dd1188ab89` · [字段定义](../../DATASET.md)*
