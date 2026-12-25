# Strategic-Automation/violin

⭐ 214 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Strategic-Automation/violin) · [官网](https://strategic-automation.github.io/violin/) · 组织维护

**给安全工程师的 Hermes 监督式 AI 渗透测试配置：48 剧本+执行护栏**

Violin 是构建在 Hermes Agent 之上的 agentic 渗透测试 profile，覆盖从侦察到安全利用验证再到报告的授权测试流程。核心机制包括：目标命令必须经 `violin_guard` 插件的执行边界（scope/phase/PTT/假设/历史校验）、签名执行回执绑定已验证发现、PTT/假设/证据/报告在上下文压缩后持久保存、按阶段路由的 8 类技能与 48 个剧本。不含项目专属凭据，模型与 provider 继承 Hermes 既有配置。要求书面授权；4.0 不迁移 3.3 目录状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个护栏工具：范围校验、有界命令执行、批量审查、心跳与取消共用一状态模型
- 已验证发现绑定签名执行回执（typed submission）
- 8 类路由技能：Web、身份认证、API、业务逻辑、LLM 安全、配置错误、网络服务
- 仓库内置 Escape Duck Store 基准定义与已知好/坏评分器 fixture

## 适用场景

- 在授权范围内运行监督式 agentic 渗透测试并生成报告
- 要求每次目标命令都有护栏校验与执行回执的安全评估
- 基于内置基准定义与评分器 fixture 做可复现评测

## 场景标签

`网络安全` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L15: Violin is a **Hermes-native agentic pentest profile** for supervised, authorised penetration tests — from reconnais
> L50:  Routed methodology A pentest orchestrator selects focused web, identity, API, business-logic, LLM-security, miscon
> L108: - Kali Linux or Parrot OS for the expected security-tool environment

## 星数曲线

```mermaid
xychart-beta
    title "Strategic-Automation/violin 星数(近 12 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 166 --> 218
    line [170, 171, 173, 175, 176, 177, 180, 191, 208, 213, 214, 214]
```

2026-12-09 170 → 2026-12-25 214（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `77d49b5b47dd` · [字段定义](../../DATASET.md)*
