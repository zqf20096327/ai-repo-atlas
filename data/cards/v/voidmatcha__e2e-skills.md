# voidmatcha/e2e-skills

⭐ 31 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/voidmatcha/e2e-skills) · [官网](https://voidmatcha.art/talks/react-day-berlin-2026-en) · 个人维护 · 中文 README

**为编码 Agent 提供检测假绿灯 E2E 测试的技能与扫描器**

面向 Playwright 与 Cypress 端到端测试的三项 Agent 技能（e2e-reviewer、e2e-debugger、playwright-test-generator）及一个免安装的只读 CLI 扫描器，用于找出在功能损坏时仍通过的 false-green 测试（如对 Locator 的 truthiness 断言等 24 种模式）。技能经 skills CLI 安装进 Claude Code、Codex 等 50+ 编码 Agent，也可作为插件安装；每条发现附严重级别、file:line、证据与修复建议。测试生成依赖 Playwright 官方 agent 与 MCP 服务器的一次性项目配置；仅支持 macOS/Linux（Windows 需 WSL）。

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

- 三个技能：测试评审（P0/P1/P2 分级+证据+修复）、失败测试修复、Playwright 测试生成
- 免安装只读扫描器：npx 运行，读出确认问题与候选问题，退出码 1 表示存在 P0
- 经 skills CLI 或插件方式安装到 Claude Code、Codex 等 50+ 编码 Agent
- 评审器检查 24 种 false-green 断言模式

## 适用场景

- 开 PR 前让 Agent 评审 Playwright/Cypress 测试中的空断言
- CI 中测试失败时让 Agent 定位原因并给出仅限测试的修复
- 新功能需要 E2E 覆盖时让 Agent 生成并扫描测试

## 场景标签

`代码审查` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5:  Claude Code and Codex skills that find the Playwright and Cypress tests that pass while your app is broken.
> L19: A **false-green test** is an end-to-end test that passes even when the behavior it names is broken (also called an 
> L39: ## Install the skills

## 星数曲线

```mermaid
xychart-beta
    title "voidmatcha/e2e-skills 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-11-27", "2026-12-09", "2026-12-20"]
    y-axis "stars" 26 --> 32
    line [27, 28, 29, 30, 31, 31]
```

2026-11-21 27 → 2026-12-20 31（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4192a58cb041` · [字段定义](../../DATASET.md)*
