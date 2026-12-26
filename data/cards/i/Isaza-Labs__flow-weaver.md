# Isaza-Labs/flow-weaver

⭐ 12 · C# · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Isaza-Labs/flow-weaver) · [官网](https://networkingdev.com/flowweaver-1?utm_source=github&utm_medium=repo&utm_campaign=fw-q4) · 组织维护

**网络自动化自托管平台：自然语言生成可审批工作流**

FlowWeaver 是一个开源、自托管的网络自动化平台：用户通过 AI 助手以自然语言描述任务，或在可视化编辑器中手动构建工作流，随后由确定性执行引擎运行。平台将设备清单、多厂商集成、环境控制、仿真、审批、运行日志与审计记录整合在一起；工作流生命周期包含 draft→QA→production 三个环境，生产晋升要求通过 QA 运行并经审批。AI 仅协助编写工作流，不绕过审查或自行执行生产变更。当前为 pre-1.0 开发版本，接口与安装细节可能变化。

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

- AI 助手生成 DAG 计划并在确认后创建工作流草稿
- 确定性执行引擎运行工作流，支持无设备仿真
- draft/QA/production 环境晋升与双人审批控制
- Admin/Operator/Viewer 默认角色与审计日志

## 适用场景

- 用自然语言描述生成网络连通性检查工作流
- 在仿真环境中验证网络变更后再推送到生产
- 集中管理多厂商网络设备的自动化与审计记录

## 场景标签

`工作流自动化` `AI 助手` `代码生成` · 领域:效率与自动化

## 证据(README 行号)

> L17: FlowWeaver is an open-source, self-hosted platform for network automation. Describe a task to the AI assistant or b
> L19: The AI helps author workflows; it does not bypass review or execute arbitrary production changes on its own. A work

## 星数曲线

```mermaid
xychart-beta
    title "Isaza-Labs/flow-weaver 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-25", "2026-12-26"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-16 11 → 2026-12-26 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `80027c1e9b4f` · [字段定义](../../DATASET.md)*
