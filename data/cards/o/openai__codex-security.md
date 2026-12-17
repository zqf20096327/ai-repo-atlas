# openai/codex-security

⭐ 14,755 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/openai/codex-security) · [官网](https://developers.openai.com/codex/security) · 组织维护

**给开发者的 AI 安全扫描 CLI/SDK：发现并修复代码漏洞**

OpenAI 提供的安全扫描工具，以 CLI（`cs`）、TypeScript SDK 与 GitHub Action 形式分发：扫描整个仓库、指定路径或 Git 变更，验证发现、生成补丁并验证修复，支持 Standard/Deep 两种扫描模式与跨仓库批量扫描。可起草 SECURITY.md、保存并导出威胁模型，发现可发布到 Codex Security Cloud 或以 SARIF/JSON/CSV 导出并跟踪到 Linear/Jira/GitHub。需要 Node.js 22.x+/24.x/26.x 与 Python 3.10+，CI 通过 API key 登录。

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

- 扫描仓库/路径/Git 变更，Deep 扫描合并相关发现
- 验证发现、生成补丁并验证修复
- 起草 SECURITY.md 并保存威胁模型，导出 SARIF/JSON/CSV
- 支持 OpenAI、Amazon Bedrock、OpenRouter、Fireworks AI 多后端

## 适用场景

- 在 CI 中每周自动扫描仓库安全漏洞
- 用 SDK 把安全扫描嵌入自有工作流
- 为项目生成和维护 SECURITY.md 与威胁模型
- 将发现同步到 Jira/Linear/GitHub 跟踪

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: Codex Security finds and investigates potential vulnerabilities in your code. You
> L210: Scans support OpenAI, Amazon Bedrock, OpenRouter, and Fireworks AI.

## 星数曲线

```mermaid
xychart-beta
    title "openai/codex-security 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 13868 --> 14835
    line [13948, 14098, 14191, 14221, 14251, 14276, 14310, 14370, 14409, 14436, 14455, 14480, 14504, 14536, 14555, 14571, 14583, 14597, 14615, 14647, 14671, 14690, 14703, 14714, 14741, 14755]
```

2026-11-18 13,948 → 2026-12-17 14,755（+807）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `8675f325df71` · [字段定义](../../DATASET.md)*
