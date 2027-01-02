# engrshoaibh/owasp-security-audit-skill

⭐ 21 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/engrshoaibh/owasp-security-audit-skill) · [官网](https://engrshoaibh.github.io/owasp-security-audit-skill/) · 个人维护

**给 AI 编码代理装的安全审计技能包，自动化 OWASP 扫描**

以 SKILL.md 形式分发的安全技能包，安装到 Claude Code、Gemini CLI、Cursor、Windsurf、Codex 等 AI 编码工具后，由代理执行七类任务：运行前检查陌生项目恶意代码、新项目安全初始化、给各工具写入安全规则文件、推送前变更检查、既有应用审计（含本地追踪页）、对运行中应用做 ZAP 被动扫描、在 GitHub Actions 中拦截不安全代码。集成 ZAP、Gitleaks、Semgrep、Trivy、Checkov 扫描器（可选，安装前询问），遵循 OWASP Top 10:2025、ASVS、MASVS 等标准。唯一必需依赖为 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令安装到 7 类 AI 编码工具（Claude Code 插件市场或 git clone）
- 陌生项目运行前恶意陷阱检查：npm 安装脚本、隐藏 require、混淆代码等
- 按工具生成对应格式的安全规则文件（.claude/rules、AGENTS.md 等）
- 代理驱动 ZAP/Gitleaks/Semgrep/Trivy/Checkov 扫描器，扫描器可选且安装前询问

## 适用场景

- 接单或面试测试项目在运行前检查是否藏恶意代码
- 新项目从第一天起配置 .gitignore、CI 安全检查、威胁模型
- 让团队所有 AI 工具统一遵守安全规则并提交到仓库
- 在 CI 中阻止不安全代码合入

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L1: # OWASP Security Skill for AI Coding Agents
> L24: You don't need to be a security expert. You ask in plain language, and the agent does the work: it explains each
> L50: The only requirement is **Python 3.10+** (`python --version`). Extra scanners are optional, and the agent

## 星数曲线

```mermaid
xychart-beta
    title "engrshoaibh/owasp-security-audit-skill 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-19", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 22
    line [5, 19, 20, 21, 21]
```

2026-12-04 5 → 2027-01-02 21（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `2d1cbe7fbf3e` · [字段定义](../../DATASET.md)*
