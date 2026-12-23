# Vasco0x4/AIDA

⭐ 533 · Python · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/Vasco0x4/AIDA) · 个人维护

**将 LLM 变成自主渗透测试 Agent 的安全评估平台**

一个自主渗透测试平台：以 Claude Code 作为 Agent 核心，对 Web 应用、API 和基础设施执行端到端安全评估。每次评估在独立 Docker 容器内运行，内置 nmap、sqlmap、ffuf、nuclei 等渗透工具；Agent 可动态生成并执行 Python 脚本、直接操作 HTTP 请求、维护持久化笔记，产出带 CVSS 4.0 评分与复现步骤的发现记录。模型经 AIDA 的 LLM 网关接入 Anthropic、OpenRouter、DeepInfra 或任意 Anthropic 兼容端点，容器内不持有 API key。面向定义测试范围并复核结果的安全从业者。README 警告仅限本地或局域网运行，勿公开暴露仪表盘。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次评估独立 Docker 容器，预装 nmap、sqlmap、ffuf、nuclei 等渗透工具
- Lead Agent 拆分任务并由 worker 子 Agent 并行执行，超范围攻击即时告警
- 发现记录自动 CVSS 4.0 评分，支持 PDF 报告导出与攻击时间线
- LLM 网关支持 Anthropic/OpenRouter/DeepInfra 及任意 Anthropic 兼容端点，容器不持密钥

## 适用场景

- 对授权范围内的 Web 应用与 API 执行自主渗透测试并复核发现
- 用 AI Chatbot 模板对聊天机器人做 prompt 注入与数据泄露探测
- 中断渗透任务后恢复会话继续复测或交接
- 跨评估聚合查看与筛选所有发现

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L23: AIDA runs Claude Code as an autonomous pentester for web applications, APIs,
> L129: The agent is Claude Code. It reaches the model through AIDA's LLM gateway, which speaks the Anthropic Messages for

## 星数曲线

```mermaid
xychart-beta
    title "Vasco0x4/AIDA 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 516 --> 534
    line [517, 519, 522, 523, 522, 523, 524, 525, 526, 529, 526, 527, 528, 530, 531, 533]
```

2026-11-24 517 → 2026-12-23 533（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `a5341f73f100` · [字段定义](../../DATASET.md)*
