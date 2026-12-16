# AlexHash847/bug-bounty-platform

⭐ 48 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/AlexHash847/bug-bounty-platform) · 个人维护

**给授权漏洞赏金研究者的本地 9-Agent 自动化平台**

本地优先的漏洞赏金研究工作台：9 个专职 agent（recon、web/code 分析、漏洞研究、验证、分诊、报告等）在单 Python 进程内运行，配 SQLite WAL 存储，无 Docker 无队列。核心机制是独立的 scope controller：对确认的资产集做 SHA-256 哈希并逐项校验请求的 scheme/port/domain/CIDR，越界请求被阻断并记录，另含 DNS-rebinding 防护、速率限制、一次性审批与 kill switch。模型经任意 OpenAI 兼容 API 接入，可按 agent 覆盖默认模型；提供 30+ 条映射到 CWE 的确定性检查与 Markdown/JSON/PDF 报告。限制：报告仅导出、发现需人工验证、代码分析不克隆仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 个专职 agent + supervisor，按 plan→recon→…→report 流水线推进
- scope controller：SHA-256 资产哈希 + scheme/port/domain/CIDR 校验 + kill switch
- 任意 OpenAI 兼容 API，支持按 agent 指定不同模型
- 30+ 条映射 CWE 的确定性规则与可复核的证据型发现

## 适用场景

- 对已授权的赏金项目做资产侦察与漏洞验证
- 在本地生成结构化漏洞报告后手动提交平台
- 限制 agent 只能在确认范围内发请求的安全自动化

## 场景标签

`网络安全` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: A local-first workbench for authorized bug bounty research. Nine agents collect facts, propose checks, validate find
> L13: - **Nine roles plus a supervisor.** Coordinator, recon, asset intelligence, web analysis, code analysis, vulnerabil
> L17: - **Model routing.** Any OpenAI-compatible API. Save a key, fetch the provider's model list, pick one default model

## 星数曲线

```mermaid
xychart-beta
    title "AlexHash847/bug-bounty-platform 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 40 --> 49
    line [41, 46, 48]
```

2026-12-14 41 → 2026-12-16 48（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `7c4d8b54c1fb` · [字段定义](../../DATASET.md)*
