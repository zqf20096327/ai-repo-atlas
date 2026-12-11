# berylliumsec/nebula

⭐ 1,184 · Python · BSD-2-Clause · 推送 2026-12-09 · [GitHub](https://github.com/berylliumsec/nebula) · [官网](https://www.berylliumsec.com) · 个人维护

**给授权渗透测试者的 AI agent 管理平台：监督代理完成安全测试**

面向授权渗透测试与安全评估场景的 agent 编排工具：用户为 Project 设定目标，多个 agent（含子代理）在选择模型或 harness（Codex/Claude/Grok）下工作，受范围、审批与预算约束。Butler 监督进程处理停滞目标并恢复，完成需带引用证据并经独立评审；完成的目标转为链接式记忆卡片供后续会话使用。附带安全浏览器、拦截重放、Kali 容器终端与 PDF 报告导出。仅支持 Linux x86_64 预览版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Butler 跨项目监督目标，自动调查并修复停滞目标
- 完成目标需引用证据，禁自审批，可选独立评审模型
- 支持 Claude/OpenAI/Gemini/Bedrock/OpenRouter/Ollama/vLLM 等提供商与用量限额切换
- 集成 Kali 容器、安全浏览器拦截重放与 PDF 报告

## 适用场景

- 在授权范围内用多个 agent 并行推进渗透测试目标
- 自动汇总多项目测试进度并在需要人工操作时提醒
- 为测试产出带证据链与签名的报告

## 场景标签

`网络安全` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Cybersecurity harness that supervises its own agents and learns from every engagement
> L45: - **Harnesses and providers.** Use Codex, Claude, or Grok as harnesses, with several accounts per vendor, or connec
> L87: Use Codex, Grok, or Claude as harnesses, or connect Claude, OpenRouter, Ollama, or vLLM as providers. Docker or Pod

## 星数曲线

```mermaid
xychart-beta
    title "berylliumsec/nebula 星数(近 21 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1155 --> 1186
    line [1157, 1159, 1161, 1162, 1163, 1162, 1161, 1162, 1163, 1167, 1169, 1170, 1173, 1176, 1177, 1178, 1179, 1180, 1181, 1184, 1184]
```

2026-11-11 1,157 → 2026-12-11 1,184（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `412ce87c671d` · [字段定义](../../DATASET.md)*
