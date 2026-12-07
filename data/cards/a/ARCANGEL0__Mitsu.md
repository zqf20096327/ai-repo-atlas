# ARCANGEL0/Mitsu

⭐ 547 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/ARCANGEL0/Mitsu) · 个人维护

**面向授权渗透测试的 agentic 框架客户端，AI 驱动侦察到后渗透**

Mitsu 是一个面向授权渗透测试工作流的 agentic 框架客户端：给定范围内目标与目标后，模型在工具循环中执行侦察、主机与服务枚举、漏洞研究与验证、后渗透等步骤。其 MCP 服务器将所选模型接入 165+ 红队工具（17 类）及外部 MCP 服务器与自定义命令封装；每个会话维护持久 Intel（目标、漏洞、证据等），可生成攻击面地图与评估报告。提供 Recon/Guided/AutoPwn 三种模式控制交互与审批规则；需 Python 3.10+，通过 uv 管理环境。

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

- MCP 服务器接入 165+ 红队工具（17 类）与外部 MCP 服务器
- 会话级持久 Intel，可生成攻击面地图与评估报告
- Recon/Guided/AutoPwn 三种模式，含审批与 sudo 对话框
- 支持 20+ 模型提供商及自定义 OpenAI/Anthropic 兼容端点

## 适用场景

- 对授权范围内目标执行自动化侦察与攻击面梳理
- 在 Guided 模式下由测试员主导、AI 分步执行取证
- 整理会话 Intel 生成渗透测试评估报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L20: Mitsu is an agentic framework client for authorized penetration-testing workflows. Given an in-scope target and obj
> L26: - **Model providers:** OpenAI, Anthropic, OpenRouter, Ollama local and cloud, DeepSeek, Groq, Mistral AI, Together 
> L81: Mitsu runs the selected model in a tool loop: it receives the session history and Intel, requests a tool when usefu

## 星数曲线

```mermaid
xychart-beta
    title "ARCANGEL0/Mitsu 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-18", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-04", "2026-12-07"]
    y-axis "stars" 534 --> 548
    line [535, 537, 538, 539, 540, 541, 542, 543, 545, 547, 547]
```

2026-11-07 535 → 2026-12-07 547（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `647181444da5` · [字段定义](../../DATASET.md)*
