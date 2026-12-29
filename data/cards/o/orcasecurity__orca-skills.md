# orcasecurity/orca-skills

⭐ 68 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/orcasecurity/orca-skills) · [官网](https://orca.security/) · 组织维护

**为 Claude Code/Codex 提供 Orca 云安全分析技能与自动修复插件**

Orca Security 官方发布的插件市场，包含两个插件：orca-skills 提供 22 个云安全分析技能（告警分诊、修复影响分析、攻击路径优化、合规差距、CVE 影响范围等），经 Orca MCP 服务器读取环境数据并生成分析结论与修复代码；security-engineer 为自主修复代理，直接调用 Orca API 并按修复逐个开 PR。支持 Claude Code、Claude Desktop 与 Codex 客户端安装，需配置 Orca MCP 服务器或 API token；orca-code-scanner 例外，本地运行 Orca CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 个云安全技能覆盖告警分诊、合规、身份、数据暴露、CVE 等场景
- security-engineer 自主修复代码并按修复开 PR
- 支持 Claude Code / Claude Desktop / Codex 三种客户端安装
- MCP 服务器为技能必需数据通道，OAuth2 或 token 认证

## 适用场景

- 日常分诊 Orca 云安全告警并生成修复建议
- 评估修复某个告警会关闭哪些问题、又会破坏哪些生产依赖
- 事件响应时追溯告警来源与攻击路径
- 代码提交前扫描刚修改的代码是否可发布

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L21: |`orca-skills`|22 skills for cloud security analysis and guided remediation through the Orca MCP server, plus `orca
> L124: **Required:** These skills need the Orca Security MCP server to access your environment data.

## 星数曲线

```mermaid
xychart-beta
    title "orcasecurity/orca-skills 星数(近 8 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-28", "2026-12-29"]
    y-axis "stars" 59 --> 69
    line [60, 62, 63, 64, 65, 67, 68, 68]
```

2026-11-30 60 → 2026-12-29 68（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `9ff86a8795e2` · [字段定义](../../DATASET.md)*
