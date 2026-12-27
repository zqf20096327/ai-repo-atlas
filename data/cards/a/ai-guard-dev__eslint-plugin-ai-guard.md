# ai-guard-dev/eslint-plugin-ai-guard

⭐ 21 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/ai-guard-dev/eslint-plugin-ai-guard) · [官网](https://getaiguard.dev) · 组织维护

**检查 AI 编码代理所写 JS/TS 代码缺陷的 ESLint 插件**

面向使用 AI 编码代理的 JavaScript/TypeScript 项目：提供 33 条 ESLint 规则（安全、可靠性、异步、AI 模式四类），检查被削弱或跳过的测试，安装前核验 npm/PyPI 包名与恶意包，扫描 CLAUDE.md/MCP 配置中的隐藏文本与提示注入，并通过 agent 钩子将检查结果回传给 Claude Code、Cursor、Codex。不调用任何 AI 模型，规则确定性输出；提供 SARIF 输出与 GitHub Action 集成。需 Node.js 20+，自述 lint 规则存在误报。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 33 条 lint 规则覆盖安全、可靠性、异步与 AI 常见模式四类
- 检查被跳过/删除的测试、eslint-disable、@ts-ignore、覆盖率下降与移除的 CI 步骤
- 安装前核验 npm 与 PyPI 包（编造名称、恶意包、仿冒包、漏洞）
- 提供 MCP server（9 个工具）与 Claude Code/Cursor/Codex 钩子集成

## 适用场景

- 在合并前拦截 AI 代理写入的未 await 的 promise、空 catch、硬编码密钥等问题
- 检测 AI 代理为通过构建而跳过或删除的测试
- 安装依赖前核验 npm/PyPI 包是否为恶意或仿冒包
- 扫描 CLAUDE.md、技能与 MCP 配置中的提示注入

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L29: AI Guard catches these with fixed rules. It works in your editor, in the terminal, in CI and inside coding agents s
> L118: ### Claude Code, Cursor and Codex

## 星数曲线

```mermaid
xychart-beta
    title "ai-guard-dev/eslint-plugin-ai-guard 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-28 21 → 2026-12-27 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `c1ea5dacd0bd` · [字段定义](../../DATASET.md)*
