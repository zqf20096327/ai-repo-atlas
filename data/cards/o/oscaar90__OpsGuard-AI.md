# oscaar90/OpsGuard-AI

⭐ 17 · Python · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/oscaar90/OpsGuard-AI) · 个人维护

**面向 GitHub PR 的两阶段 AI 安全门禁**

以 GitHub Action 和 CLI 形式运行的安全门禁：Gate 1 在本地用确定性规则毫秒级检出硬编码密钥与已知危险模式；Gate 2 将 diff 发送给 LLM 做语义审查，输出风险评分与 APPROVE/BLOCK 判定。采用 fail-closed 设计——AI 调用失败时返回 BLOCK；大 diff 会被截断以控制延迟与成本。通过 OpenRouter API key 接入 LLM，README 标注每次语义扫描约 $0.001。仓库规则集中于 opsguard.yml 配置文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两阶段架构：本地正则密钥检测先行，LLM 语义审查在后
- fail-closed：AI 错误返回 BLOCK 而非 APPROVE
- 大 diff 截断，控制延迟与成本
- 以 GitHub Action 数行配置接入 PR 流程

## 适用场景

- 在 PR 合并前拦截硬编码密钥与 SQL 注入等危险改动
- 审查 Copilot 等编码代理生成的代码安全性
- 为缺少专职 AppSec 评审的团队提供合并前检查门禁

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3:  AI security gate for GitHub Actions that blocks vulnerable pull requests before merge.
> L20: OpsGuard is a two-stage security gate for pull requests:
> L85: Git Diff -> Gate 1: Local Regex -> Gate 2: LLM Review -> APPROVE / BLOCK

## 星数曲线

```mermaid
xychart-beta
    title "oscaar90/OpsGuard-AI 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-04 17 → 2027-01-02 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a3e88c92e37c` · [字段定义](../../DATASET.md)*
