# voidmatcha/e2e-skills

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/voidmatcha/e2e-skills) · [官网](https://voidmatcha.art/talks/react-day-berlin-2026-en) · 个人维护

**给开发者用 agent 技能找出通过但失效的 E2E 测试**

提供三个 Claude Code / Codex 技能（e2e-reviewer、e2e-debugger、playwright-test-generator）和一个无需 AI 的命令行扫描器，用于发现 Playwright 和 Cypress 测试中在功能损坏时仍然通过的假绿测试（false-green）。每个发现附带严重级别、file:line、证据与修复建议；reviewer 默认只读，debugger 只改测试文件，扫描器可在本地或 CI 运行。通过 skills CLI 可安装到 50+ 个编码 agent，另提供 24 种模式目录与 ESLint 规则。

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

- e2e-reviewer/e2e-debugger/playwright-test-generator 三个 agent 技能
- e2e-skills scan 扫描器不使用模型，可在本地或 CI 运行
- 通过 skills CLI 安装到 50+ 个编码 agent
- 24 种假绿测试模式目录，发现按 P0/P1/P2 分级

## 适用场景

- 合并 AI 生成的 Playwright/Cypress 测试前审查是否存在假绿
- CI 中测试通过但线上功能损坏时定位无效断言
- 修复红掉的 E2E 测试且不让 agent 改动产品代码
- 为新功能生成 Playwright 测试覆盖

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5:  Claude Code and Codex skills that find the Playwright and Cypress tests that pass while your app is broken.
> L28: A **false-green test** is an end-to-end test that passes even when the behavior it names is broken (also called an 
> L54: npx --yes skills@1.5.21 add voidmatcha/e2e-skills#v3.12.1 --skill '*' -g -a claude-code   # Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "voidmatcha/e2e-skills 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-09", "2026-12-28", "2026-12-31"]
    y-axis "stars" 29 --> 33
    line [30, 31, 32, 32]
```

2026-12-01 30 → 2026-12-31 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `cb03964a0073` · [字段定义](../../DATASET.md)*
