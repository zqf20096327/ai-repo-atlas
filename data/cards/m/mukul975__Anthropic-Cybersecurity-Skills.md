# mukul975/Anthropic-Cybersecurity-Skills

⭐ 38,464 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) · [官网](https://mahipal.engineer/Anthropic-Cybersecurity-Skills/) · 个人维护

**为 AI agent 提供 818 项结构化网络安全技能的知识库**

社区维护的网络安全技能库，含 818 条遵循 agentskills.io 标准的技能，覆盖 34 个安全域（云安全、SOC、威胁狩猎、取证、红队等）。每条技能以 YAML frontmatter + Markdown 工作流构成，映射到 MITRE ATT&CK、NIST CSF 2.0、ATLAS、D3FEND、AI RMF、F3 六个框架，宣称渐进式披露降低 token 消耗。通过 npx 或 git clone 安装后供 Claude Code、Copilot、Cursor 等平台直接使用；README 明确为社区项目，与 Anthropic PBC 无隶属关系，并要求仅授权合法使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 48.1 天,年发版 4,15 位贡献者
- 涨星:近 1 天 **+80**(自 20261016 起算)
- 安装:npm 包 `skills` 月下载 23,786,800
- 平台:— · 协议:MCP

## 能力要点

- 818 条技能覆盖 34 个安全域，遵循 agentskills.io 开放标准
- 映射 6 个行业框架（ATT&CK v19.1、NIST CSF 2.0、ATLAS、D3FEND、AI RMF、MITRE F3）
- 渐进式披露结构：frontmatter 约 30 token 扫描，完整加载 500–2,000 token
- 含 MITRE F3 金融欺诈框架的 94 条欺诈相关技能（Positioning/Monetization 战术）

## 适用场景

- 给我的安全分析 agent 补充 DFIR/威胁狩猎的专家工作流
- 让 Claude Code 或 Cursor 按标准 playbook 执行内存取证、事件响应
- 按 ATT&CK/CSF 映射检索特定战术或合规场景的技能

## 场景标签

`网络安全` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L33: This repo contains **818 structured cybersecurity skills** spanning **34 security domains**, each following the age
> L123: **Anthropic Cybersecurity Skills** is not a collection of scripts or checklists. It is an **AI-native knowledge ba
> L100: Works immediately with Claude Code, GitHub Copilot, OpenAI Codex CLI, Cursor, Gemini CLI, and any agentskills.io-c

## 星数曲线

```mermaid
xychart-beta
    title "mukul975/Anthropic-Cybersecurity-Skills 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 36965 --> 38573
    line [37099, 37154, 37190, 37230, 37275, 37343, 37400, 37437, 37487, 37525, 37592, 37631, 37665, 37730, 37780, 37862, 37950, 37997, 38056, 38117, 38163, 38215, 38254, 38352, 38387, 38439, 38439]
```

2026-12-04 37,099 → 2027-01-02 38,439（+1,340）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `685f70ce7ee0` · [字段定义](../../DATASET.md)*
