# PerryLink/dsh-doublecheck

⭐ 63 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/PerryLink/dsh-doublecheck) · [官网](https://www.npmjs.com/package/dsh-doublecheck) · 组织维护 · 中文 README

**DeepSeek Harness 的交付质量门禁插件：审需求、测代码、裁决可交付**

面向 DeepSeek Harness 的社区插件（与官方无关），由 grill 与 guard 两行组成，监听可重放的持久会话日志，将 grill→design→red→green→review→verify 六阶段纪律落成内置技能、模型工具与四阶段交付门禁，输出 deliverable/rework 裁决及可贴入 PR 的 gate-report.md 与供 CI 消费的 gate-report.json（可转 SARIF）。需求与测试证据阶段零模型调用，评审用只读分叉 subagent；声明零外联、落盘前密钥脱敏。要求 Node >=24.9.0 且 DSH 版本区间固定，版本兼容窗口较窄。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四阶段交付门禁（/gate run）：需求、测试证据、实现一致性、评审结论，红灯即判 rework
- 需求与测试证据阶段零模型调用，事实全部从持久会话日志重放折叠
- gate-report 支持 SARIF 2.1.0 与退出码约定，可接入 GitHub Code Scanning
- 只读评审沙箱预设，无外部网络请求，报告不含源码与会话正文

## 适用场景

- 让 AI 编码代理的每次交付先过需求拷问与红绿测试再交接
- 在 CI/PR 流水线里用门禁报告做质量状态检查
- 判定 rework 后配合 checkpoint 插件回滚基线重新迭代

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L10: *Delivery quality gate for DeepSeek Harness: grill the requirements, test the implementation, prove the delivery, a
> L24: `dsh-doublecheck` 由 `doublecheck-grill` 与 `doublecheck-guard` 两个插件行组成，共同监听同一份可重放的持久会话日志。它将 `grill → design → red → 
> L54: - **四阶段交付门禁（`/gate run`）**：依次折叠需求询问（0 模型调用）、测试证据（0 模型调用，识别退出码与覆盖率）、实现一致性（只读分叉评审者）与评审结论（自动复用 `dsh-auto-review` 或本地评审

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-doublecheck 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-06", "2026-12-23"]
    y-axis "stars" 60 --> 64
    line [61, 62, 63, 63]
```

2026-11-24 61 → 2026-12-23 63（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `cdb40dfd64b3` · [字段定义](../../DATASET.md)*
