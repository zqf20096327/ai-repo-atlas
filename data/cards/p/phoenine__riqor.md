# phoenine/riqor

⭐ 28 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/phoenine/riqor) · [官网](https://github.com/phoenine/riqor) · 个人维护 · 中文 README

**给编码 Agent 的测试交付 CLI：从需求到证据链**

Riqor 是一个 AI 辅助的软件测试工作区，将需求、风险、测试点、用例、自动化、执行证据与报告串联为可追溯链路，输出可评审的测试交付物。其本体是 agent-next CLI（记录 Run State、检查依赖、执行 Stage Gate 质量门），AI 对话与分析由 Codex 或 Hermes Agent 等 agent 宿主承担，仓库内置 requirement-analysis、test-case-design、automation、reporting、zentao-sync 等 Skills 供宿主调用。远程写入与共享环境变更需显式确认。通过 venv + pip install -e 安装，.env 配置 ZenTao/GitLab/Lark 凭据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 需求→测试点→用例→自动化→证据→报告的可追溯工作流（Run State + Stage Gate）
- 内置 8 个通用 Skills，经 .agents/skills 符号链接供 Codex/Hermes 发现调用
- 知识库经 proposal/confirm 流程更新，页面隐式覆盖被拒绝且保留历史版本
- doctor/plan/gate 等命令共享同一执行链，兼容命令保留在统一 CLI 后

## 适用场景

- 为新功能设计测试并产出可评审的测试用例
- 为 bug 或代码变更规划回归覆盖
- 组织版本验收测试及其支撑证据
- 从已评审用例生成 API 自动化测试

## 场景标签

 · 领域:软件工程/QA 测试工具

## 证据(README 行号)

> L25: Riqor is designed to run in agent environments such as Codex and Hermes Agent.
> L26: The agent handles conversation and analysis, while the underlying `agent-next`
> L27: CLI records workflow state, checks dependencies, and enforces quality gates.

## 星数曲线

```mermaid
xychart-beta
    title "phoenine/riqor 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-08"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-12-02 28 → 2026-12-08 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `0cea3eba6f05` · [字段定义](../../DATASET.md)*
