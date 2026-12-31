# lenamonj/jeffy-loop

⭐ 14 · Shell · MIT · 推送 2026-12-18 · [GitHub](https://github.com/lenamonj/jeffy-loop) · 个人维护

**基于 Claude Code 的自动找 bug、修复并验证的循环工具**

作为 Claude Code 的验证 harness 运行：输入 /jeffy 后审计代码库、发现问题、修复并在提交前逐项验证修复，直到新一轮审计通过。完成需满足三道门：新审计无 High/Medium 发现、一个未参与运行的独立 AI agent 对抗性复核签署、测试 shell 重跑通过；修复破坏测试则回滚，循环从不 push。以 pip/uv 包发布并安装为 Claude Code skill，另有 RSI 机制让其按周/月对自身流程做沙箱化评审，最终决定由人作出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三道收敛门：新审计、独立对抗 evaluator 签署、测试重跑
- 修复破坏测试即回滚，hook 与循环均被禁止 push
- 以 Claude Code skill 形式安装，/jeffy 启动、/cancel-jeffy 随时终止
- 公布 132 个开源项目的运行记录（含失败），85 个 PR 被上游合并

## 适用场景

- 在本地仓库自动巡检并修复 bug，提交前逐项验证
- 向第三方开源项目提交经过验证的修复 PR
- 对代码库做一轮新的安全/缺陷审计

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L13: The model writes the patch. The harness around it decides whether that patch can be trusted. Jeffy Loop is a verifi
> L41: You need Claude Code, signed in once, and git. Each installer checks for everything else and asks before installing

## 星数曲线

```mermaid
xychart-beta
    title "lenamonj/jeffy-loop 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-13", "2026-12-31"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-02 13 → 2026-12-31 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `cde3b8ae2263` · [字段定义](../../DATASET.md)*
