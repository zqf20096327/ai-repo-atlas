# yyexee/prompt-injection

⭐ 257 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/yyexee/prompt-injection) · [官网](https://yyexee.github.io/prompt-injection/) · 个人维护 · 中文 README

**面向 AI agent 技能与提示词文件的注入漏洞扫描器**

在安装 Claude Code / Codex CLI / Gemini CLI 等使用的 SKILL.md 与提示词文件之前执行安全检查，覆盖 prompt injection、数据外泄、权限提升、供应链、MCP 工具投毒等 71 条模式/17 类风险。采用两阶段分析：静态规则（AST、污点追踪、YARA）默认本地运行，可选开启 LLM 语义评估；输出终端/JSON/Markdown/SARIF 报告与 0–100 风险分。支持 Git 仓库、URL、zip、目录等多格式输入，并提供基线与误报抑制机制。Python 3.12+，Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 71 条漏洞模式、17 类风险类别的静态规则扫描
- 可选 LLM 语义分析（--llm，通过 PROMPT_INJECTION_PROVIDER 配置端点）
- Terminal / JSON / Markdown / SARIF 多格式报告与 0–100 风险评分
- 基线与 glob 误报抑制，重扫只看新问题

## 适用场景

- 安装第三方 AI agent skill 前做一次安全检查
- CI 流程中以 SARIF 输出接入扫描结果
- 批量递归扫描目录中的全部 skills 文件

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: **AI agent skills 与提示词文件的注入扫描器** — 71 条漏洞模式 / 17 类风险；静态规则 + 可选 LLM 语义分析；终端 / JSON / Markdown / SARIF 报告 + 0–100 风险评分
> L15: `prompt_injection` 在安装 AI agent skill（Claude Code / Codex CLI / Gemini CLI 等使用的 `SKILL.md` 与提示词文件）之前先做一次安全检查：
> L24: - **两阶段分析**：快速静态分析 + 可选 LLM 语义评估

## 星数曲线

```mermaid
xychart-beta
    title "yyexee/prompt-injection 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 256 --> 258
    line [257, 257]
```

2026-12-30 257 → 2027-01-02 257（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `81adafbe3592` · [字段定义](../../DATASET.md)*
