# ai-guard-dev/eslint-plugin-ai-guard

⭐ 22 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ai-guard-dev/eslint-plugin-ai-guard) · [官网](https://getaiguard.dev) · 组织维护

**为 AI 生成的 JS/TS 代码提供 33 条 ESLint 检查与 agent 钩子**

面向使用 AI 编码 agent 的团队：33 条固定规则覆盖安全（13）、可靠性（6）、异步（5）、AI 常见模式（9）四类，另提供弱化测试检测、npm/PyPI 包名核验、agent 配置（CLAUDE.md/MCP/workflow）注入扫描。不调用任何 AI 模型，结果确定性；通过 hooks 接入 Claude Code、Cursor、Codex，在 agent 试图以跳过测试收尾时拦截一次。提供 SARIF 输出接入 GitHub Code Scanning，lint 规则存在一定误报率（README 自报 45% 复核正确率）。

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

- 33 条固定规则，不调用 AI 模型，结果可复现
- 检测被跳过/删除的测试与被移除的 CI 步骤
- npm/PyPI 包名核验：编造包名、仿冒包与已知恶意包
- MCP server 提供 9 个工具供 AI 客户端调用

## 适用场景

- 在合并前拦截 AI agent 写出的未 await promise、空 catch、硬编码密钥
- 阻止 agent 通过跳过或削弱测试来让构建变绿
- 安装依赖前核验 npm/PyPI 包是否为仿冒或恶意包
- 在 PR 中把问题标注到具体代码行

## 场景标签

 · 领域:开发者工具/代码质量与安全

## 证据(README 行号)

> L29: AI Guard catches these with fixed rules. It works in your editor, in the terminal, in CI and inside coding agents s
> L54: |**Code**|33 lint rules for JavaScript and TypeScript|`ai-guard run`|

## 星数曲线

```mermaid
xychart-beta
    title "ai-guard-dev/eslint-plugin-ai-guard 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-01"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-12-03 21 → 2027-01-01 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `483b319c6fb7` · [字段定义](../../DATASET.md)*
