# ARCANGEL0/Mitsu

⭐ 575 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/ARCANGEL0/Mitsu) · 个人维护

**给授权渗透测试者的 agentic 红队框架，覆盖侦察到后渗透**

Mitsu 是面向授权渗透测试工作流的 agentic 框架客户端：给定范围内目标与目标后，模型在工具循环中执行侦察、主机/服务枚举、漏洞研究与验证及后渗透。其 MCP 服务器将所选模型接入 165+ 个红队工具（17 类）、外部 MCP 服务器与自定义命令包装器；每个会话维护独立 Intel（目标、漏洞、证据、账户等），可生成攻击面地图与评估报告。提供 Recon、Guided、AutoPwn 三种模式控制交互与审批规则。需 Python 3.10+，可用 pip、GitHub 脚本或 uv 安装。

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

- MCP 服务器接入 165+ 红队工具（17 类）及自定义 CLI 包装器
- 会话级持久 Intel 并可生成攻击面地图与评估报告
- 三种模式：Recon（被动）、Guided（人工引导）、AutoPwn（范围内自主）
- 支持 OpenAI/Anthropic/Ollama 等 20+ 模型提供商及自定义兼容端点

## 适用场景

- 在授权范围内让 Agent 自主完成侦察到后渗透的测试流程
- 用 Guided 模式逐步引导并审批每个测试动作
- 把会话 Intel 转成交互式攻击面地图或评估报告

## 场景标签

`网络安全` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L20: Mitsu is an agentic framework client for authorized penetration-testing workflows. Given an in-scope target and obj
> L27: - **Mitsu’s MCP server** connects models to a catalog of 165+ Red Team Armory tools across 17 categories, plus cust

## 星数曲线

```mermaid
xychart-beta
    title "ARCANGEL0/Mitsu 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 545 --> 576
    line [547, 548, 549, 550, 553, 560, 567, 569, 571, 572, 573, 574, 574]
```

2026-12-04 547 → 2027-01-02 574（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `732e4b312f8b` · [字段定义](../../DATASET.md)*
