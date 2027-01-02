# Dawn-Technology/aicelerate

⭐ 14 · Python · 推送 2026-12-30 · [GitHub](https://github.com/Dawn-Technology/aicelerate) · 组织维护

**面向开发团队的 AI agent 技能插件市场，覆盖交付流程**

Dawn Technology 维护的 agent 插件市场，核心为 aimate 插件：围绕 idea→PRD→spec→ticket→实现→PR 的软件交付流程提供一组可复用技能，包括工单准备与实现、PR 审查与反馈解决、CI 修复、架构起草与漂移检查、OWASP ASVS 与 WCAG 审计、测试指南等。通过 GitHub Copilot app、Copilot CLI 或 VS Code 安装，并以 symlink 清单方式兼容 Claude Code。要求具备 Copilot 席位的组织账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 SPEC→PLAN→BUILD→REVIEW 流程的技能集（prepare-ticket、implement-ticket、review-pr 等）
- implement-ticket 在隔离 worktree 构建、运行仓库自检并开启 PR/MR
- check 阶段提供 OWASP ASVS 与 WCAG 2.1/2.2 AA 静态审计
- 通过 symlink 清单兼容 Claude Code（Windows 需 core.symlinks=true）

## 适用场景

- 把 Jira/GitHub/GitLab 工单转写为 agent 可执行的 brief 并实现开 PR
- 对开放 PR 做二次审查、批量解决评审意见并修复红 CI
- 对代码库做安全（ASVS）与可访问性（WCAG）静态审计
- 起草架构文档并检测设计与实际运行的漂移

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: An agent plugin marketplace by Dawn Technology, containing the `aimate` plugin with reusable skills for support in o
> L9: Add the marketplace `Dawn-Technology/aicelerate` once, then install the `aimate` plugin. Pick your client:
> L53: The loop itself is two steps: `prepare-ticket` makes the ticket buildable, `implement-ticket` builds it and opens t

## 星数曲线

```mermaid
xychart-beta
    title "Dawn-Technology/aicelerate 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-17", "2027-01-02"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-12-04 12 → 2027-01-02 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `c9411db96881` · [字段定义](../../DATASET.md)*
