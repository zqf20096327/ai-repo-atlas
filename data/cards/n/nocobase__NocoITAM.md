# nocobase/NocoITAM

⭐ 12 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/nocobase/NocoITAM) · [官网](https://www.nocobase.com/solution-itam) · 组织维护 · 中文 README

**基于 NocoBase 的开源 IT 资产管理系统，配备审批与 MDM 差异 AI 代理**

构建在 NocoBase 之上的 IT 资产管理系统，覆盖设备、耗材、软件许可从采购到报废的全生命周期，以及入职发放、离职回收、夜间与 Intune/Jamf Pro 按序列号同步对账。AI 部分包括：审批助理在采购审批前核对库存与历史价格并起草意见、MDM 差异跟进代理分发处理任务、页面侧 Asset Steward 问答代理，以及粘贴报价单/发票自动填单等 11 处 AI 辅助。代理提出建议，人工确认执行。支持自托管，Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3 个代理：Asset Steward 页面问答、审批助理、MDM 差异跟进
- 每晚同步 Microsoft Intune 与 Jamf Pro 并按序列号匹配差异
- 粘贴/拖入报价单、发票、送货单自动填写采购单并核对数量、序列号、保修
- 业务规则以纯文本编写，每个代理的方法是可编辑的技能

## 适用场景

- IT 部门统一登记设备、耗材与软件许可的全生命周期
- 新员工入职按岗位套装一键配齐设备，离职全程追踪回收
- 每晚核对 MDM 平台与资产台账的差异并分派处理
- 采购审批前让代理核查库存与闲置设备是否可覆盖

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L15: NocoITAM is an open-source IT asset management system built on NocoBase. Traditional ITAM tools are ledgers kept by
> L26: - **3 agents, and AI where the work is done.** Asset Steward to talk to on every page: it answers from the records 
> L89: Add a model service with its key on **System settings → AI → Model services**, such as DeepSeek, OpenAI, Claude, Ge

## 星数曲线

```mermaid
xychart-beta
    title "nocobase/NocoITAM 星数(近 7 点)"
    x-axis ["2026-10-28", "2026-11-08", "2026-11-10", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2 --> 13
    line [3, 4, 5, 10, 11, 12, 12]
```

2026-10-28 3 → 2026-12-28 12（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `cc7c399e064c` · [字段定义](../../DATASET.md)*
