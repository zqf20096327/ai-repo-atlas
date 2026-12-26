# ai-guard-dev/eslint-plugin-ai-guard

⭐ 21 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ai-guard-dev/eslint-plugin-ai-guard) · [官网](https://getaiguard.dev) · 个人维护

**面向 AI 辅助 JS/TS 代码的确定性 ESLint 守护插件与 CI 门禁**

基于 ESLint 原生 AST 引擎的规则插件与 CLI，针对 AI 编码助手产出的代码模式提供 33 条确定性规则与 4 个预设。功能包括：检测被削弱的测试与被移除的检查（integrity）、npm/PyPI 包名校验与恶意包拦截（verify-deps）、面向 Claude Code/Cursor/Codex 的 hooks 将发现结果回传给 agent、STDIO MCP 服务器（9 个工具）、pre-commit 门禁，以及输出 SARIF 2.1.0 供 GitHub Code Scanning 使用。README 明确声明它不是 AI 检测器，也不替代 ESLint，而是扩展 ESLint。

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

- 33 条确定性规则，覆盖 Security/Reliability/Async/AI Patterns 四类
- ai-guard integrity 检测测试削弱、新增 suppressions 与 CI 步骤移除
- 为 Claude Code、Cursor、Codex 提供 hooks 与 9 工具的 STDIO MCP 服务器
- verify-deps 拦截不存在的包名、typosquat 与 OpenSSF 恶意包记录

## 适用场景

- 在 CI 中拦截 AI 助手引入的空 catch、浮动 Promise、硬编码密钥等问题
- 审计提交中是否有被跳过或删除的测试与被调低的 lint/coverage 配置
- 安装依赖前校验包名是否存在并检查恶意包与漏洞记录
- 让 agent 编码过程中实时收到检查结果并在引入问题时被暂停一次

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7:  Deterministic AST safety layer and CI guardrails for AI-assisted JavaScript and TypeScript code.
> L30: - **ESLint plugin** with 33 deterministic rules and 4 presets (`recommended`, `strict`, `security`, `agent`)
> L35: - **Hooks for Claude Code, Cursor and Codex** (`ai-guard init-hooks`): findings go back to the agent as it works, a

## 星数曲线

```mermaid
xychart-beta
    title "ai-guard-dev/eslint-plugin-ai-guard 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-27 21 → 2026-12-26 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 low · 依据 README sha `3ca8e2ad4b38` · [字段定义](../../DATASET.md)*
