# ai-guard-dev/eslint-plugin-ai-guard

⭐ 21 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ai-guard-dev/eslint-plugin-ai-guard) · [官网](https://getaiguard.dev) · 组织维护

**针对 AI 生成 JS/TS 代码的确定性 ESLint 守护与 CI 检查工具**

以 ESLint 插件、CLI、GitHub Action 与 MCP server 形式提供的静态检查层：包含 33 条确定性 AST 规则（安全/可靠性/异步/AI 模式四类）与 4 个预设，检测悬浮 Promise、空 catch、硬编码密钥、SQL 拼接等模式；提供完整性检查（识别被削弱的测试与压制的检查）、npm/PyPI 包名校验（防不存在包与 typosquat）、Pre-commit 门禁，并以 SARIF 2.1.0 对接 GitHub Code Scanning。面向使用 AI 编码助手的 JS/TS/Python 开发者，明确声明不是 AI 检测器、不替代 ESLint。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 33 条确定性 AST 规则分安全/可靠性/异步/AI 模式四类，带 4 个预设
- integrity 检测削弱测试、新增 suppression、CI 步骤删除等改动
- verify-deps 校验 npm/PyPI 包名、恶意版本与 typosquat
- 为 Claude Code/Cursor/Codex 提供 hooks，经 MCP server（9 工具）供本地 agent 使用

## 适用场景

- 在 CI 中拦截 AI 助手引入的异步与安全隐患
- 防止提交中被削弱的测试与被关闭的检查
- 安装依赖前校验包名是否真实存在

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L29: - **ESLint plugin** with 33 deterministic rules and 4 presets (`recommended`, `strict`, `security`, `agent`)
> L34: - **Hooks for Claude Code, Cursor and Codex** (`ai-guard init-hooks`): findings go back to the agent as it works, a

## 星数曲线

```mermaid
xychart-beta
    title "ai-guard-dev/eslint-plugin-ai-guard 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-23 21 → 2026-12-22 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 low · 依据 README sha `cf581a55a889` · [字段定义](../../DATASET.md)*
