# microsoft/copilot-agent-inventory-samples

⭐ 30 · MIT · 推送 2026-12-16 · [GitHub](https://github.com/microsoft/copilot-agent-inventory-samples) · 组织维护

**给租户管理员盘点 Microsoft 365 租户内 Copilot 代理的示例方案集**

微软提供的示例代码集合，演示如何用 Microsoft Graph Package Management (Inventory) API 程序化获取租户内部署的 Copilot 代理清单。包含六个示例：声明式代理（Agent Steward 已弃用、Agent Warden 为推荐替代）、Power Platform 自定义连接器、Power Automate 同步流、PowerShell 脚本及即将发布的 Attestation 方案。API 支持列出代理、读取元数据、识别重复/孤立代理并支撑治理流程。前提是租户持有 Microsoft Agent 365 许可证；示例定位为参考实现而非生产就绪方案。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Graph Package Management API（/v1.0/copilot/admin/catalog/packages）枚举租户内 Copilot 代理
- 示例覆盖声明式代理、Power Platform 连接器、Power Automate 流与 PowerShell 脚本多种形态
- 支持识别重复、孤立或低使用率代理并支撑认证与生命周期治理流程
- Agent Warden 支持阻断/解除阻断/重新分配部署范围，依赖预同步的 SharePoint 列表以适配大租户

## 适用场景

- 盘点租户内所有 Copilot 代理并同步到 SharePoint 列表供管理员筛选查看
- 通过 Power Automate 流或 Power Apps 读取与过滤代理元数据
- 治理场景下对代理做重复合并建议与生命周期管理

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: A collection of sample solutions that demonstrate what is possible with the **Microsoft Graph Package Management (In
> L13: All samples in this repository are built on the Microsoft Graph Package Management API (`/v1.0/copilot/admin/catalo
> L19: - Listing all Copilot agents available in a tenant.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/copilot-agent-inventory-samples 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-19", "2026-12-25"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-11-26 28 → 2026-12-25 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `553711721446` · [字段定义](../../DATASET.md)*
