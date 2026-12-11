# openai/codex-security

⭐ 14,647 · TypeScript · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/openai/codex-security) · [官网](https://developers.openai.com/codex/security) · 组织维护

**AI 驱动的代码安全扫描 CLI 与 SDK：查找、验证并修复漏洞**

OpenAI 提供的 Codex Security CLI 与 TypeScript SDK，用于发现、调查和修复代码中的安全漏洞。支持扫描仓库、指定路径或 Git 变更（含 Deep Scan 去重模式），验证候选发现、生成补丁并验证已有修复，起草 SECURITY.md 策略与威胁模型，可将发现同步到 Linear/Jira/GitHub 并导出 SARIF/JSON/CSV。可在 Codex 会话中作为插件使用，也可通过 CLI、SDK、GitHub Action 或 Docker Compose 批量扫描运行。需 Node.js 22.13.0+ 与 Python 3.10+；部分请求需 Trusted Access for Cyber。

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

- 扫描仓库/路径/Git 变更，Deep Scan 输出去重发现
- 验证候选发现、生成补丁并验证已有修复
- 起草 SECURITY.md 与威胁模型，导出 SARIF/JSON/CSV
- 支持 OpenAI、Amazon Bedrock、OpenRouter、Fireworks AI 多后端

## 适用场景

- 在终端扫描仓库并产出带源码证据的安全报告
- 在 CI 中通过 GitHub Action 周期性自动扫描
- 将扫描发现同步到 Linear/Jira/GitHub 跟踪
- 用 Docker Compose 批量扫描多仓库

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: Codex Security helps you find, investigate, and fix vulnerabilities in your code.
> L5: `@openai/codex-security` CLI and TypeScript SDK.
> L208: Scans support OpenAI, Amazon Bedrock, OpenRouter, and Fireworks AI. Bedrock uses AWS

## 星数曲线

```mermaid
xychart-beta
    title "openai/codex-security 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 12112 --> 14877
    line [12342, 13067, 13511, 13616, 13763, 13948, 14098, 14191, 14221, 14251, 14276, 14310, 14370, 14409, 14436, 14455, 14480, 14504, 14536, 14555, 14571, 14583, 14597, 14615, 14647, 14647]
```

2026-11-12 12,342 → 2026-12-11 14,647（+2,305）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `5140bdf96eda` · [字段定义](../../DATASET.md)*
