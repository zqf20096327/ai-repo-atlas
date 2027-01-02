# voidmatcha/e2e-skills

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/voidmatcha/e2e-skills) · [官网](https://voidmatcha.art/talks/react-day-berlin-2026-en) · 个人维护

**为编码 Agent 提供审查/修复/生成 E2E 测试的技能与扫描器**

面向 Playwright 与 Cypress 端到端测试的工具集：三个可在 Claude Code、Codex 等 50+ 编码 Agent 中安装的技能（e2e-reviewer 审查、e2e-debugger 修复、playwright-test-generator 生成），以及一个无需 AI、可在本地或 CI 运行的 npx 扫描器。核心检测对象是 false-green 测试——功能损坏时仍通过的测试，按 P0/P1/P2 分级输出 file:line、证据与修复建议。附带 24 条模式目录、eslint 规则贡献及 24 个上游合并 PR 记录。需要 Node.js 22+。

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

- e2e-reviewer/e2e-debugger/playwright-test-generator 三个 Agent 技能
- 无需 AI 的 npx 扫描器，输出确定性结果，可在 CI 运行
- 发现按 P0/P1/P2 分级，附 file:line、证据与修复建议
- 24 条 false-green 模式目录与 eslint-plugin-playwright/cypress 规则贡献

## 适用场景

- 提交 PR 前让 Agent 审查 Playwright/Cypress 测试是否真的有效
- CI 中用扫描器机械检查无法失败的断言
- 测试失败时用 e2e-debugger 定位 FLAKY/APP-REGRESSION 等原因
- 为 AI 生成的 E2E 测试做验证，防止假绿通过

## 场景标签

`代码审查` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L28: A **false-green test** passes even when the behavior it claims to check is broken. `e2e-skills` provides three open
> L43: Run this command from your project root with Node.js 22 or later. No separate installation is needed. The scanner r

## 星数曲线

```mermaid
xychart-beta
    title "voidmatcha/e2e-skills 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-28", "2027-01-02"]
    y-axis "stars" 29 --> 33
    line [30, 31, 32, 32]
```

2026-12-03 30 → 2027-01-02 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `87e17469dec1` · [字段定义](../../DATASET.md)*
