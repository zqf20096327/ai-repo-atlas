# criptogus/agentic-crm

⭐ 9 · Go · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/criptogus/agentic-crm) · [官网](https://zeroagency.ai/products/agentic-crm) · 个人维护 · 中文 README

**给 AI agent 团队用的自托管 CRM，记录每个承诺的证据**

一个自托管 CRM，销售、SDR、线索生成与 CRM 经理类 agent 通过 MCP 工具共享同一管道。产品本身不含模型，模型与发送连接器由外部 agent 运行时提供；CRM 负责状态、证据与规则：承诺绑定会议原话引文、消息按文本哈希经 owner 批准或按规则自治发送、幂等写入防重复发送、返回回执。单二进制 + SQLite 存储，支持角色范围、读写审计与 LGPD/GDPR 请求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- MCP 原生：20 个类型化工具，支持 GrokBot/Claude Code/Codex 等客户端
- 承诺-回执链路：原话引文、按文本哈希批准、单次发送回执
- 角色与可见性：lead_gen/sdr/sales/crm_manager 预设与 scope 控制
- 单 Go 二进制 + SQLite，本地 worker 事件驱动唤醒，空闲不耗 token

## 适用场景

- 为 agent 销售团队提供带审批的管道状态层
- 记录每次外联承诺与完成回执，防重复发送
- 多家代理公司各用一套 workspace 管理客户线索

## 场景标签

 · 领域:企业应用/CRM

## 证据(README 行号)

> L3: ### The open-source CRM your AI agents run, with proof that every promise was kept.
> L41: |Primary user|A person clicking through screens|AI agents calling typed MCP tools|
> L107: The CRM keeps state, evidence and rules; your agent runtime supplies the model and the

## 星数曲线

```mermaid
xychart-beta
    title "criptogus/agentic-crm 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2 --> 10
    line [3, 8, 9, 9]
```

2026-12-12 3 → 2026-12-28 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `93e6a908b833` · [字段定义](../../DATASET.md)*
