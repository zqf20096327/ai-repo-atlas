# penai-sec/penai-chat

⭐ 7 · TypeScript · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/penai-sec/penai-chat) · 组织维护 · 中文 README

**给安全工程师的自然语言 AI 自动化渗透测试操作台**

PenAI Chat 是 PenAI 自动化渗透测试系统的开源操作端：React 18 SPA 加零依赖 Node.js/TypeScript BFF 网关，本身不含执行引擎，须连接运行中的 PenAI Core（或实现 chat-api-v1.openapi.json 协议的兼容后端）并持有其签发的访问令牌。安全工程师可通过自然语言发起端到端渗透测试，实时观察多 Agent 侦察、漏洞发现、因果攻击路径与确定性验证，审计全部托管流量，扩展 Skills 与 MCP 工具，并通过 5 大 IM 平台接收进度与高风险审批。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Agent 协作：CopilotAgent 意图编排、ReconAgent 侦察、PentestReActAgent 漏洞利用链、ReportAgent 报告
- 确定性验证门：独立执行器区分『已证明安全影响』与『待验证』
- 全量托管流量审计，支持 HAR/Burp 导入
- 内置 Chrome DevTools 浏览器 MCP（29 个工具）与自定义 MCP Server 注册审计

## 适用场景

- 用自然语言发起并跟踪端到端授权渗透测试
- 审计自动化测试产生的全部 HTTP/TCP 流量与载荷
- 在 IM（企业微信/飞书/钉钉/QQ/微信）里跟进进度并审批高风险操作
- 从已验证案例生成结构化评估报告并导出

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L11: **PenAI** is an enterprise-grade **multi-agent collaborative AI automated penetration testing and continuous attack
> L22: > - `PenAI Chat` contains **only** the standalone user-facing Web SPA and stateless BFF proxy gateway (`AGPL-3.0-on
> L23: > - **This repository cannot execute security workflows standalone.** It depends on a running upstream **`PenAI Cor

## 星数曲线

```mermaid
xychart-beta
    title "penai-sec/penai-chat 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-30"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-26 7 → 2026-12-30 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6107d306aa60` · [字段定义](../../DATASET.md)*
