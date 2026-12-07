# NMitchem/SkillScan

⭐ 10 · Python · MIT · 推送 2026-03-04 · [GitHub](https://github.com/NMitchem/SkillScan) · 个人维护

**给 AI agent SKILL.md 技能文件做恶意模式安全扫描的工具**

SkillScan 是面向 AI agent 技能文件（SKILL.md）的安全扫描 CLI，提供三段检测流水线：静态分析（8 个内置分析器 + 59 条 YAML 规则，覆盖提示注入、MCP 安全、数据外泄、供应链、Unicode 攻击等 7 类）、LLM 行为预测（让 LLM 角色扮演 agent 模拟运行时行为，捕捉时间触发与延迟激活攻击）、Docker Sandbox 实测（microVM 中真实执行并埋设蜜罐金丝雀文件）。支持 JSON/SARIF 输出、GitHub Action 集成与一键安装扫描。Python 3.10+；沙箱测试需 Docker Desktop 且在 CI 中不可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三段流水线：静态分析、LLM 行为预测、Docker Sandbox 真实执行
- 8 个内置分析器 + 59 条 YAML 规则，覆盖 7 类威胁（提示注入/MCP/外泄/凭据等）
- 蜜罐金丝雀文件（假凭据/SSH 密钥/API token）检测数据窃取行为
- 输出 JSON/SARIF，可经 GitHub Action 上报至 Security tab

## 适用场景

- 安装第三方 agent 技能前先扫描是否含恶意模式
- 在 CI 中拦截携带供应链攻击的技能文件合入
- 用沙箱实测观察技能运行时是否窃取凭据

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: SkillScan detects malicious patterns in SKILL.md agent skill files before they
> L50: **Predict** -- LLM behavioral dry-run that simulates what an agent would actually
> L133: Test mode runs the skill with a real AI agent inside a Docker Sandbox

## 星数曲线

```mermaid
xychart-beta
    title "NMitchem/SkillScan 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-07"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-04 10 → 2026-12-07 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `143b8d11562a` · [字段定义](../../DATASET.md)*
