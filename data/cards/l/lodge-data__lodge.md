# lodge-data/lodge

⭐ 115 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/lodge-data/lodge) · [官网](https://lodgelabs.ai) · 组织维护

**把公司数据建模为本体的开源业务基础设施，供员工与 AI agent 安全构建**

以业务本体为核心的企业级数据与运营平台：将分散在各系统中的资源与人员统一建模为带权限的业务对象，提供身份解析、多源连接器、Python/SQL 转换、copy-on-write 分支（diff/审批/合并）、动作审批与写回、字段级访问控制及审计追踪。内置 MCP 服务器与继承调用者权限的 agent 运行时，提供 App Builder 构建运营应用。Docker Compose 自托管核心栈（Postgres、Redis、API、worker、Python 沙箱等），Apache-2.0 开放核心，另有云端与版本说明（L155 起）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一等本体建模与多源身份解析、重复审查队列
- copy-on-write 分支：diff、审批、合并与回滚
- 继承调用者权限的 MCP 服务器与 agent 运行时
- 60+ 连接器与 40+ 写回连接器、防篡改审计日志

## 适用场景

- 把 ERP/CRM/数据库等分散数据整合成统一业务对象模型
- 让 AI agent 在受权限管控的数据上执行受审批的写回操作
- 按字段级权限向不同角色展示同一业务对象的不同视图
- 在治理数据之上构建内部运营应用与自动化

## 场景标签

`知识图谱` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L27: The way to start is to model the resources and people from the data first class: identify each real supplier, order
> L93: The built-in chat and agents need a model. Open **Admin -> AI** and add an API key from OpenAI, Google AI Studio, O
> L139: |**Permission-Aware Agents & MCP**|Native MCP server and agent runtime that inherit the caller's exact roles, reco

## 星数曲线

```mermaid
xychart-beta
    title "lodge-data/lodge 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 0 --> 125
    line [7, 16, 21, 115]
```

2026-12-27 7 → 2027-01-01 115（+108）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b82301cba6ed` · [字段定义](../../DATASET.md)*
