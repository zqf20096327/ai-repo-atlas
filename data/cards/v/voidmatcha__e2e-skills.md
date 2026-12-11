# voidmatcha/e2e-skills

⭐ 31 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/voidmatcha/e2e-skills) · [官网](https://voidmatcha.art/talks/react-day-berlin-2026-en) · 个人维护

**为编码 agent 提供 E2E 测试假绿检测的技能集与扫描器**

提供三个开源 agent skills（e2e-reviewer / e2e-debugger / playwright-test-generator）和一个免费命令行扫描器，面向使用 Playwright 与 Cypress 的前端团队，识别“假绿测试”（应用行为损坏时仍通过的 E2E 测试）。reviewer 按 P0/P1/P2 输出问题与证据，debugger 对失败测试给出仅改测试的修复，generator 经 Playwright 官方 agent 与 MCP 服务器生成新测试；扫描器无需安装项目依赖即可只读扫描，含 24 种测试反模式目录。限制：review/修复支持 Playwright 与 Cypress，生成仅支持 Playwright；macOS/Linux 优先，原生 Windows 不支持，需 Node.js 22+。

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

- 24 种假绿测试模式检测，按 P0/P1/P2 分级并附证据与修复
- 三个 skills 在 Claude Code、Codex 等 50+ 编码 agent 中运行
- npx 扫描器 30 秒只读扫描，无需安装项目依赖
- 修复仅限测试代码，不修改产品代码或削弱断言

## 适用场景

- 上线前审查 agent 生成的 Playwright/Cypress 测试是否存在恒真断言
- CI 中失败测试的原因定位与仅测试侧修复
- 定期扫描开源项目 E2E 套件中的关键流程假绿

## 场景标签

`代码审查` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L19: A **false-green test** is an end-to-end test that passes even when the behavior it names is broken (also called an 
> L27: **Works with** best-practice skills and Playwright's official test agents, which help you write tests: `e2e-skills`
> L71: For another supported agent, use the same command with `-a <agent>`. Avoid `--all` (`npx --yes skills@1.5.21 add vo

## 星数曲线

```mermaid
xychart-beta
    title "voidmatcha/e2e-skills 星数(近 7 点)"
    x-axis ["2026-11-12", "2026-11-16", "2026-11-23", "2026-11-25", "2026-11-27", "2026-12-09", "2026-12-11"]
    y-axis "stars" 25 --> 32
    line [26, 27, 28, 29, 30, 31, 31]
```

2026-11-12 26 → 2026-12-11 31（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `9b9ff9f8cb39` · [字段定义](../../DATASET.md)*
