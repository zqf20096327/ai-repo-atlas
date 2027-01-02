# PerryLink/dsh-doublecheck

⭐ 64 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/PerryLink/dsh-doublecheck) · [官网](https://www.npmjs.com/package/dsh-doublecheck) · 组织维护 · 中文 README

**给 DeepSeek Harness 交付加四阶段质量门禁的插件**

DSH 社区插件，由 grill 与 guard 两个插件行组成：内置 4 项纪律技能（需求拷问、红绿 TDD、交付评审、交付证明）与 3 个模型工具，将 grill→design→red→green→review→verify 流程落成四阶段交付门禁，输出 deliverable/rework 裁决与 gate-report.md/json，另附转 SARIF 的 CLI 供 CI 消费。事实从持久会话日志重放折叠，需求与测试证据阶段零模型调用，声明零外联、落盘前密钥脱敏。依赖 DeepSeek Harness 0.3.x 与特定 Node 版本，为社区插件与官方无关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四阶段交付门禁（/gate run），任一红灯判 rework
- 基于持久会话日志重放折叠，恢复或分叉会话结果一致
- 需求与测试证据阶段零模型调用，只读分叉评审者
- gate-report 可转 JSON/SARIF 2.1.0 供 CI 上传

## 适用场景

- AI 辅助开发交付前用门禁裁决可交付或返工
- 把质量门禁结果接入 CI 流水线与 PR 状态检查
- 团队固化需求对齐与红绿 TDD 工程纪律

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: *Delivery quality gate for DeepSeek Harness: grill the requirements, test the implementation, prove the delivery, a
> L24: `dsh-doublecheck` 由 `doublecheck-grill` 与 `doublecheck-guard` 两个插件行组成，共同监听同一份可重放的持久会话日志。它将 `grill → design → red → 
> L59: - **纪律守卫（`doublecheck-guard`）**：提供 `remind` / `warn` / `block` 三档强度的需求共识门禁、红/绿测试证据门禁与可选分叉对抗式评审。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-doublecheck 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-28", "2027-01-02"]
    y-axis "stars" 61 --> 65
    line [62, 63, 64, 64]
```

2026-12-03 62 → 2027-01-02 64（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `3583aa829228` · [字段定义](../../DATASET.md)*
