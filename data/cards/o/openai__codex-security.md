# openai/codex-security

⭐ 14,455 · TypeScript · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/openai/codex-security) · [官网](https://developers.openai.com/codex/security) · 组织维护

**面向开发团队的安全漏洞扫描 CLI 与 SDK：查找、验证并修复代码漏洞**

OpenAI 提供的 Codex Security CLI 与 TypeScript SDK，用于查找、调查和修复代码中的安全漏洞。支持扫描仓库、指定路径或 Git 变更（含 Deep 扫描去重），验证候选发现、生成补丁、验证已有修复；可起草 SECURITY.md 策略并保存威胁模型，将结果发布到 Codex Security Cloud 或导出 SARIF/JSON/CSV，集成 Linear/Jira/GitHub 工单。提供 GitHub Action 与 Docker Compose 批量扫描。要求 Node.js 22.13+/24.x/26.x 与 Python 3.10+；扫描可经 OpenAI、Amazon Bedrock、OpenRouter 等多个推理后端；部分功能需 Trusted Access for Cyber。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫描仓库/路径/Git 变更，Deep 扫描并去重发现
- 验证候选发现、生成补丁并验证已有修复
- 导出 SARIF/JSON/CSV，集成 Linear/Jira/GitHub
- 提供 CLI、TypeScript SDK、GitHub Action 与 Docker Compose 批量扫描

## 适用场景

- 在终端扫描仓库并阅读带源码证据的报告
- 在 CI 中自动化安全扫描与补丁验证
- 批量扫描多个仓库并跟踪工单修复
- 起草 SECURITY.md 策略并导出威胁模型

## 场景标签

`网络安全` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: Codex Security helps you find, investigate, and fix vulnerabilities in your code.
> L4: Use its security workflows in Codex, or automate them with the
> L5: `@openai/codex-security` CLI and TypeScript SDK.

## 星数曲线

```mermaid
xychart-beta
    title "openai/codex-security 星数(近 27 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 10866 --> 14781
    line [11212, 11226, 11242, 11255, 11264, 11269, 11275, 11192, 11330, 11362, 11635, 12342, 13067, 13511, 13616, 13763, 13948, 14098, 14191, 14221, 14251, 14276, 14310, 14370, 14409, 14436, 14455]
```

2026-10-27 11,212 → 2026-11-29 14,455（+3,243）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ea15b16676ca` · [字段定义](../../DATASET.md)*
