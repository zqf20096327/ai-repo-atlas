# openai/codex-security

⭐ 14,714 · TypeScript · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/openai/codex-security) · [官网](https://developers.openai.com/codex/security) · 组织维护

**给开发者用的代码安全漏洞扫描与修复 CLI/SDK**

OpenAI 的安全工作流 CLI 与 TypeScript SDK：扫描仓库、指定路径或 Git 变更，验证候选漏洞、生成补丁并核验已有修复，可生成 SECURITY.md 策略与威胁模型，结果支持导出 SARIF/JSON/CSV 并同步到 Linear/Jira/GitHub。需 Node.js 22.13+/24.x/26.x 与 Python 3.10+，CLI 需登录；CI 环境用 OPENAI_API_KEY 或 CODEX_API_KEY。支持 OpenAI、Amazon Bedrock、OpenRouter、Fireworks AI 多个模型提供方，并提供 GitHub Actions 与 Docker Compose 批量扫描方式；本地 serve 命令与浏览器面板已移除。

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

- 扫描仓库/路径/Git 变更，Deep 扫描返回去重结果
- 验证候选漏洞、生成补丁并核验既有修复
- 导出 SARIF/JSON/CSV，集成 Linear/Jira/GitHub 与 GitHub Actions
- 支持 OpenAI、Amazon Bedrock、OpenRouter、Fireworks AI 提供方

## 适用场景

- 在终端对仓库做安全扫描并获取报告与补丁
- 在 CI 流水线中自动定期扫描代码漏洞
- 批量扫描多个仓库并跟踪发现项到工单系统
- 生成与维护 SECURITY.md 安全策略文档

## 场景标签

`网络安全` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: Codex Security helps you find, investigate, and fix vulnerabilities in your code.
> L5: `@openai/codex-security` CLI and TypeScript SDK.
> L15: - Scan repositories, selected paths, or Git changes. Deep scans repeat Standard scans and return their deduplicated

## 星数曲线

```mermaid
xychart-beta
    title "openai/codex-security 星数(近 25 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 13668 --> 14809
    line [13763, 13948, 14098, 14191, 14221, 14251, 14276, 14310, 14370, 14409, 14436, 14455, 14480, 14504, 14536, 14555, 14571, 14583, 14597, 14615, 14647, 14671, 14690, 14703, 14714]
```

2026-11-16 13,763 → 2026-12-15 14,714（+951）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `c69ffd125f94` · [字段定义](../../DATASET.md)*
