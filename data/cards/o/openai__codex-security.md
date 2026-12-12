# openai/codex-security

⭐ 14,690 · TypeScript · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/openai/codex-security) · [官网](https://developers.openai.com/codex/security) · 组织维护

**给开发者的 AI 安全扫描 CLI/SDK：查找、验证并修复代码漏洞**

OpenAI 发布的安全工具，提供 CLI（cs / codex-security）与 TypeScript SDK 两种形态：扫描仓库、指定路径或 Git 变更，验证候选发现、生成补丁并验证已有修复；可生成 SECURITY.md 策略与威胁模型草稿，按自定 rubric 评估严重性并从 Git 历史建议负责人。结果可发布到 Codex Security Cloud，跟踪到 Linear/Jira/GitHub，导出 SARIF/JSON/CSV。要求 Node.js 22.13+（22.x）或 24/26.x 与 Python 3.10+，支持 GitHub Actions 定时扫描与 Docker Compose 批量扫描；部分网络安全请求与受保护发现需要 Trusted Access for Cyber。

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

- 扫描仓库、路径或 Git 变更，Deep Scan 返回去重后的发现
- 验证候选发现、生成补丁并验证已有修复
- 草拟 SECURITY.md 与威胁模型，导出 SARIF/JSON/CSV
- 扫描后端支持 OpenAI、Amazon Bedrock、OpenRouter、Fireworks AI

## 适用场景

- 在 CI 中对仓库做每周安全扫描并按严重性阈值报告
- 用自然语言在 Codex 会话里对认证授权做定向扫描并请求补丁
- 把扫描发现同步到 Linear/Jira/GitHub 跟踪
- 为多仓库应用做可恢复的批量安全审查

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: Codex Security helps you find, investigate, and fix vulnerabilities in your code.
> L15: - Scan repositories, selected paths, or Git changes. Deep scans repeat Standard scans and return their deduplicated
> L16: - Validate candidate findings, generate patches, and verify existing fixes.

## 星数曲线

```mermaid
xychart-beta
    title "openai/codex-security 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 12907 --> 14831
    line [13067, 13511, 13616, 13763, 13948, 14098, 14191, 14221, 14251, 14276, 14310, 14370, 14409, 14436, 14455, 14480, 14504, 14536, 14555, 14571, 14583, 14597, 14615, 14647, 14671]
```

2026-11-13 13,067 → 2026-12-12 14,671（+1,604）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `0dfe1ad2db36` · [字段定义](../../DATASET.md)*
