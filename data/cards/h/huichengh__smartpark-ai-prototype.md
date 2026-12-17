# huichengh/smartpark-ai-prototype

⭐ 88 · Python · 推送 2026-12-13 · [GitHub](https://github.com/huichengh/smartpark-ai-prototype) · [官网](https://smartpark-prototype.app.workbuddy.host/?sharecode=OZRLZ6WAJN) · 个人维护 · 中文 README

**面向园区运营方的多租户 AI 智能体管理平台原型**

「基于 AI Agent 的产业园区项目管理研究」配套的原型验证平台，验证多园区、多租户场景下的数据模型、权限体系与 Agent 编排思路。后端 FastAPI + SQLite（可切 PostgreSQL），前端 React 18 + TypeScript，含 144 个 API、68 张表、23 个页面、12 个 AI 子智能体与 25 个工具。权限采用 RBAC + 数据范围双模型，AI 输出分 L1-L3 三级，L3 高影响动作强制人工审批；默认 AGENT_MODE=rule 为本地确定性推理，不依赖外部大模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 12 个 AI 子智能体 + 25 个工具，输出统一为八段式结构并附证据链
- RBAC + 数据范围双模型：15 角色 × 207 权限点，后端查询下推过滤
- L3 高影响动作强制人工审批，AI 不执行任何写操作
- 默认本地确定性推理（rule 模式），可切换为 llm 模式接入大模型

## 适用场景

- 验证多园区多租户运营场景的数据模型与权限设计
- 体验 AI 智能体在有审批约束下的经营决策辅助
- 参考 AI 输出分级管控与审计日志的实现方式
- 作为园区运营管理系统的原型验证基础

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L34: 3. **AI 智能体** —— 问「某空置楼层怎样出租收益更高？」，它会真调计算引擎并返回
> L58: 23 个前端页面 / 15 个角色 / 207 个权限点 / 12 个 AI 子智能体 + 25 个工具。
> L170: `AGENT_MODE=rule`（默认）为**本地确定性推理**：同一问题在相同数据下必然得到同一结论，

## 星数曲线

```mermaid
xychart-beta
    title "huichengh/smartpark-ai-prototype 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-27", "2026-11-28", "2026-12-16", "2026-12-17"]
    y-axis "stars" 87 --> 96
    line [95, 94, 95, 88, 88]
```

2026-11-18 95 → 2026-12-17 88（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `3b8e599ea02e` · [字段定义](../../DATASET.md)*
