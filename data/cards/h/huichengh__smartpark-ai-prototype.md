# huichengh/smartpark-ai-prototype

⭐ 86 · Python · 推送 2026-12-13 · [GitHub](https://github.com/huichengh/smartpark-ai-prototype) · [官网](https://smartpark-prototype.app.workbuddy.host/?sharecode=OZRLZ6WAJN) · 个人维护 · 中文 README

**面向园区运营方的 AI Agent 多租户管理平台原型**

「园智汇」是产业园区运营平台的研究原型，验证多园区多租户下的数据模型、RBAC 权限与 AI Agent 编排思路。后端 FastAPI + SQLite（可切 PostgreSQL），前端 React 18 + TypeScript，含 144 个 API、68 张表、23 个页面、15 角色与 12 个 AI 子智能体。AI 默认走本地规则推理（AGENT_MODE=rule），可切换为接入大模型；财务数字由纯函数引擎计算，L3 高影响动作强制人工审批。README 明确声明仅为原型，性能、安全未按生产标准打磨，数据为模拟数据。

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

- 12 个 AI 子智能体 + 25 个工具，AI 输出统一八段式并附证据链
- RBAC（15 角色 × 207 权限点）+ 数据范围过滤双层权限模型
- 默认 AGENT_MODE=rule 本地确定性推理，零外部依赖；可切换 llm 模式接入大模型
- 八道自动校验脚本与浏览器端到端巡检工具

## 适用场景

- 验证多园区多租户运营场景的数据模型与权限体系是否成立
- 研究 AI Agent 在园区经营分析中的编排与审批约束模式
- 本地一键启动演示，向管理方展示园区运营决策闭环

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L34: 3. **AI 智能体** —— 问「某空置楼层怎样出租收益更高？」，它会真调计算引擎并返回
> L58: 23 个前端页面 / 15 个角色 / 207 个权限点 / 12 个 AI 子智能体 + 25 个工具。
> L170: `AGENT_MODE=rule`（默认）为**本地确定性推理**：同一问题在相同数据下必然得到同一结论，

## 星数曲线

```mermaid
xychart-beta
    title "huichengh/smartpark-ai-prototype 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-11-28", "2026-12-16", "2026-12-20", "2026-12-23"]
    y-axis "stars" 85 --> 96
    line [95, 94, 95, 88, 86, 86]
```

2026-11-24 95 → 2026-12-23 86（-9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c893110f1be8` · [字段定义](../../DATASET.md)*
