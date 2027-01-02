# lodge-data/lodge

⭐ 115 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/lodge-data/lodge) · [官网](https://lodgelabs.ai) · 组织维护

**企业级业务本体平台：让员工与 AI agent 在受治理的业务对象上构建与操作**

开源的业务级基础设施，将公司数据建模为一等业务本体（供应商、订单、人员等对象及其关联），在此之上提供身份解析、60+ 连接器、写时复制项目分支、审批队列与外部系统回写、记录/字段级访问控制、操作应用构建，以及继承调用者权限的 agent 运行时与 MCP 服务器。面向需要在 AI 参与下安全运营的企业；自托管通过 Docker Compose 运行，采用开放核心模式（Apache-2.0 核心，另有 Lodge Cloud 托管版）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一等业务本体建模与多源身份解析、去重审核队列
- 写时复制项目分支：diff 变更、审批后合并，可回退
- 权限感知的原生 MCP 服务器与 agent 运行时，继承调用者角色与标记
- 60+ 连接器与受治理的外部系统写回及审计日志

## 适用场景

- 把分散在各业务系统里的数据整合为统一的公司本体
- 让 AI agent 在权限约束下读写公司业务数据
- 通过审批与审计控制对 ERP/CRM 等系统的自动回写
- 自托管搭建供团队与 agent 共用的业务运营平台

## 场景标签

`知识图谱` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L93: The built-in chat and agents need a model. Open **Admin -> AI** and add an API key from OpenAI, Google AI Studio, O
> L141: |**Permission-Aware Agents & MCP**|Native MCP server and agent runtime that inherit the caller's exact roles, reco
> L148: |Capability|Lodge (Open Core)|Palantir Foundry / AIP|Read-only Ontology Layers|Ad-hoc Internal Apps / BI|

## 星数曲线

```mermaid
xychart-beta
    title "lodge-data/lodge 星数(近 5 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 125
    line [7, 16, 21, 115, 115]
```

2026-12-27 7 → 2027-01-02 115（+108）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ff923099cf2f` · [字段定义](../../DATASET.md)*
