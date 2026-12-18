# penai-sec/penai-workbench

⭐ 7 · TypeScript · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/penai-sec/penai-workbench) · 组织维护 · 中文 README

**面向安全工程师的 AI 渗透测试操作工作台（前端+BFF 网关）**

PenAI Workbench 是 PenAI 自动化渗透测试系统的开源操作端：React 18 SPA 与零依赖 Node.js/TypeScript BFF 网关，本身不含执行引擎，需连接运行中的 PenAI Core（或实现其 openapi 规范的后端）与 pai_wb_ 令牌。通过自然语言发起端到端渗透测试，实时观察多 Agent 侦察、漏洞发现、攻击路径链与确定性验证，审计全部托管流量，扩展 Skills 与 MCP 工具，并经 5 大 IM 平台接收进度与审批高风险操作。仅限授权测试场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Agent 协作渗透：CopilotAgent/ReconAgent/PentestReActAgent/ReportAgent 等分工编排
- 确定性验证门：独立执行器将『已证明影响』与『待验证』严格分离，结论附可复现证据
- 零第三方运行时依赖网关：仅用 Node.js 22 标准库，非 root 只读文件系统容器
- 5 大 IM（企业微信/微信/飞书/QQ/钉钉）机器人通知与移动端 H5 审批

## 适用场景

- 对已授权目标发起自然语言端到端自动化渗透测试
- 审计自动化测试产生的全部 HTTP/TCP 流量与 Payload
- 从 IM 或手机端跟进任务进度并审批高风险操作
- 管理可复用的渗透 Skills 与自定义 MCP Server

## 场景标签

`网络安全` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: **PenAI** is an enterprise-grade **multi-agent collaborative AI automated penetration testing and continuous attack
> L22: > - `PenAI Workbench` contains **only** the standalone user-facing Web SPA and stateless BFF proxy gateway (`AGPL-3
> L23: > - **This repository cannot execute security workflows standalone.** It depends on a running upstream **`PenAI Cor

## 星数曲线

```mermaid
xychart-beta
    title "penai-sec/penai-workbench 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 3 --> 8
    line [4, 6, 7, 7]
```

2026-12-12 4 → 2026-12-18 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `acf373dbfae7` · [字段定义](../../DATASET.md)*
