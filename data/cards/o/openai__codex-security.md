# openai/codex-security

⭐ 14,597 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/openai/codex-security) · [官网](https://developers.openai.com/codex/security) · 组织维护

**给开发者的 AI 代码安全扫描 CLI/SDK：发现、验证并修复漏洞**

OpenAI 发布的安全 CLI 与 TypeScript SDK，用于在代码仓库中查找、调查并修复漏洞：扫描整个仓库、指定路径或 Git 变更，验证候选发现、生成补丁并核验已有修复，支持按自定义评级标准评估严重度、起草 SECURITY.md 策略并导出威胁模型。可通过 Codex 会话插件使用，也可在 CI 或容器中自动化运行；发现可追踪到 Linear/Jira/GitHub 并导出 SARIF/JSON/CSV。需要 Node.js 22.13+ 与 Python 3.10+，扫描按调查时间计费，本地 serve 与浏览器仪表盘已移除。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI（cs 命令）与 TypeScript SDK 双形式，GitHub Actions 工作流示例
- Standard/Deep 两种扫描模式，支持仓库、路径、Git 变更范围
- 扫描后生成补丁、验证已有修复、按自定义评级标准评估严重度
- 导出 SARIF/JSON/CSV，可发布至 Codex Security Cloud 或自定义端点

## 适用场景

- 在 CI 中对仓库做周期性安全扫描并生成报告
- 让 AI 对候选漏洞发现进行验证并生成修复补丁
- 为项目起草 SECURITY.md 安全策略并保存威胁模型
- 在 Linear/Jira/GitHub 中追踪漏洞发现并导出 SARIF 报告

## 场景标签

`网络安全` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: Codex Security helps you find, investigate, and fix vulnerabilities in your code.
> L5: `@openai/codex-security` CLI and TypeScript SDK.
> L45: npm install --global @openai/codex-security

## 星数曲线

```mermaid
xychart-beta
    title "openai/codex-security 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 10852 --> 14937
    line [11192, 11330, 11362, 11635, 12342, 13067, 13511, 13616, 13763, 13948, 14098, 14191, 14221, 14251, 14276, 14310, 14370, 14409, 14436, 14455, 14480, 14504, 14536, 14555, 14571, 14583, 14597]
```

2026-11-07 11,192 → 2026-12-07 14,597（+3,405）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `b5ce1f2c9189` · [字段定义](../../DATASET.md)*
