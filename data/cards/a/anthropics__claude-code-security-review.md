# anthropics/claude-code-security-review

⭐ 7,466 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/anthropics/claude-code-security-review) · 组织维护

**用 Claude 分析 PR 代码变更安全漏洞的 GitHub Action**

一个 GitHub Action，在 PR 打开时用 Claude 对 diff 做语义级安全分析，识别注入、鉴权缺陷、密钥泄露、加密问题等多类漏洞，并按行号以评论形式反馈严重级别与修复建议。内置误报过滤（自动排除 DoS、限流等低影响项），支持自定义扫描与过滤指令、目录排除、模型与超时配置；提供 Claude Code 的 /security-review 斜杠命令版本。README 明确说明未做 prompt injection 加固，只应用于可信 PR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仅分析 PR 变更文件的 diff-aware 扫描
- 识别 10 类漏洞（注入、鉴权、加密、供应链、XSS 等）
- 内置误报过滤，排除 DoS/限流等低影响发现
- 提供 Claude Code /security-review 斜杠命令集成

## 适用场景

- 在 PR 流程中自动评论安全发现
- 团队按自身安全目标定制误报过滤规则
- 在本地开发环境用 /security-review 审查待提交改动

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: An AI-powered security review GitHub Action using Claude to analyze code changes for security vulnerabilities. This 
> L7: - **AI-Powered Analysis**: Uses Claude's advanced reasoning to detect security vulnerabilities with deep semantic un

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/claude-code-security-review 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 7108 --> 7498
    line [7140, 7158, 7185, 7205, 7227, 7241, 7253, 7269, 7277, 7285, 7297, 7317, 7332, 7335, 7342, 7344, 7359, 7370, 7391, 7400, 7406, 7412, 7422, 7426, 7448, 7461, 7466]
```

2026-11-27 7,140 → 2026-12-26 7,466（+326）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `5fc8433270fd` · [字段定义](../../DATASET.md)*
