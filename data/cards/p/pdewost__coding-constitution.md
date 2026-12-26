# pdewost/coding-constitution

⭐ 19 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/pdewost/coding-constitution) · 个人维护

**为 AI 编码 agent 提供可执行章程与 hook 强制层**

一套经批准的编码章程与跨 harness 的强制执行层：政策在 spec/POLICY_CORE.md 中统一定义，由各 harness 的适配器翻译为 hook（Claude Code 适配器随附）。机制包括会话冷启动上下文注入（ANCHOR）、逐提示提醒（GUARDRAIL）、交接恢复（HANDOFF）、编辑后语法门（COMPILE-GATE）、收尾验证门（CLOSEOUT-GATE）、独立评审凭证（VERIFY-GATE）、不可逆操作拒绝钩及上下文限额政策。带自检测试、发布前密钥扫描脚本 publish_scan.py，并记录两轮模型复审与修订历史。明确声明 deny 钩是纵深防御而非沙箱。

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

- 政策统一定义于 POLICY_CORE.md，经薄适配器翻译为各 harness 的 hook
- VERIFY-GATE 要求独立锚定评审并发放可花费一次的凭证（receipt v3）
- publish_scan.py 以代码强制发布前密钥门，支持 --root/--terms/--exceptions 等参数
- 自带修订学说（Art. 11）与两轮外部模型复审记录

## 适用场景

- 为使用 AI 编码 agent 的项目加一层可机械执行的治理规则
- 在会话冷启动时自动注入项目状态与章程上下文
- 阻止 agent 不可逆删除类操作并要求编辑后验证

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: > Governance for agentic coding that you **run**, not just write down.
> L70: The policies are defined once in `spec/POLICY_CORE.md` (harness-neutral) and translated by a thin

## 星数曲线

```mermaid
xychart-beta
    title "pdewost/coding-constitution 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-13", "2026-12-26"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-27 18 → 2026-12-26 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `51c4949d4dbc` · [字段定义](../../DATASET.md)*
