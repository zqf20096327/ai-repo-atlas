# kirollosatef/quadruple-verification

⭐ 17 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/kirollosatef/quadruple-verification) · [官网](https://kirollosatef.github.io/quadruple-verification/) · 组织维护

**给 Claude Code 加四道实时校验闸门，拦截不安全与虚构的 AI 代码**

以 Claude Code 插件形式发布的质量闸门工具，通过 hook 系统在代码写入文件系统前拦截操作：4 个校验周期覆盖代码质量（TODO/占位代码）、安全（eval、硬编码密钥、SQL 注入、XSS）、输出整体审查与研究性声明的来源核验，共 28 条规则，含 JSONL 审计日志与可选 LLM 顾问分析。零依赖，需 Node.js ≥18 与 Claude Code CLI；也支持 Codex 与 Copilot CLI，并可在 Git hooks/CI 中脱离 agent 运行同一套规则。MIT 许可。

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

- 4 个校验周期、28 条规则，写入前实时拦截（regex 快速闸门 <50ms）
- 研究性 .md 声明核验：阻断模糊措辞、未验证统计与缺失来源 URL
- JSONL 全量审计日志与三级合并配置（默认/用户/项目）
- 提供 45 场景 A/B 基准与对比表格

## 适用场景

- 团队规模化使用 Claude Code 时拦截占位代码与硬编码密钥
- AI 生成研究报告时强制声明附来源 URL
- 在 Git hooks 或 CI 中对暂存改动运行同一套规则

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L21: Quadruple Verification intercepts Claude Code operations **in real time**, before code hits the filesystem. Regex f
> L127: The plugin uses Claude Code's hook system to intercept operations at three points:

## 星数曲线

```mermaid
xychart-beta
    title "kirollosatef/quadruple-verification 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-23 17 → 2026-12-24 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ef0b82d2bc9a` · [字段定义](../../DATASET.md)*
