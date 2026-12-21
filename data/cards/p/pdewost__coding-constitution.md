# pdewost/coding-constitution

⭐ 19 · Python · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/pdewost/coding-constitution) · 个人维护

**为 AI 编码代理提供可执行的章程与钩子强制治理套件**

一套从作者真实多项目工作区洁净提取的 AI 编码代理治理套件：以章程文件定义政策，经 harness 中立的 POLICY_CORE 翻译为各工具的钩子适配器，含会话上下文注入、语法检查门、结束前验证门、删除类操作拒绝、上下文窗口警戒、循环次数约束与钩子完整性校验等机制。附对抗式评审流程记录与发布前密钥扫描脚本。当前为 Claude Code 适配器版本，钩子经外部模型评审并以失败测试复现每个发现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 政策在 spec/POLICY_CORE.md 单点定义，经适配器翻译到具体 harness
- COMPILE-GATE/CLOSEOUT-GATE/VERIFY-GATE 在编辑与结束环节实施强制检查
- 钩子完整性由 governance/hooks_approved.sha256 校验，篡改即报告
- publish_scan.py 脚本在发布前强制执行密钥扫描门

## 适用场景

- 为使用 Claude Code 的项目引入钩子级强制规则
- 约束 AI 代理的破坏性删除与归档操作
- 在代理结束回合前强制要求运行过测试验证

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: # Coding Constitution — an Enforcement Regime for AI Coding Agents
> L70: The policies are defined once in `spec/POLICY_CORE.md` (harness-neutral) and translated by a thin
> L74: (CONTEXT-GUARD, below). The Claude Code adapter ships the rest, each with fire/no-fire cases in its self-test (Self

## 星数曲线

```mermaid
xychart-beta
    title "pdewost/coding-constitution 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-13", "2026-12-21"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-11-22 17 → 2026-12-21 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1e0d9728d8ed` · [字段定义](../../DATASET.md)*
