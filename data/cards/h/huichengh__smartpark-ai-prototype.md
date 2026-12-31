# huichengh/smartpark-ai-prototype

⭐ 86 · Python · 推送 2026-12-30 · [GitHub](https://github.com/huichengh/smartpark-ai-prototype) · [官网](https://smartpark-prototype.app.workbuddy.host/?sharecode=OZRLZ6WAJN) · 个人维护 · 中文 README

**面向园区运营方的 AI Agent 多租户管理平台研究原型**

「基于 AI Agent 的产业园区项目管理研究」配套的原型验证平台，用四个模拟园区演示经营决策、项目变更、多人审批与 AI 辅助分析。技术栈为 FastAPI + SQLite + React/TypeScript，含 23 个页面、68 张表、15 角色 207 权限点、12 个 AI 子智能体与 25 个工具。默认 AGENT_MODE=rule 走本地确定性规则引擎，不依赖外部大模型；高风险动作强制人工审批，所有演示数据显式标注。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 12 个 AI 子智能体 + 25 个工具，默认本地规则引擎运行，无需配置大模型
- RBAC + 数据范围双模型，15 角色 × 207 权限点，后端查询时下推过滤
- AI 权限三级：L3 高影响动作必须人工审批，AI 不得自行执行
- 自带 check_release.py 等回归脚本与浏览器端到端巡检工具

## 适用场景

- 验证园区经营决策工作台与续租风险任务的闭环流程
- 演示多租户数据隔离与不同角色的权限范围
- 评估 AI 辅助分析在项目变更影响推演中的表现

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L64: 面向**多园区、多租户**场景的一体化运营平台原型。整合空间资产、招商运营、企业经营、合同财务、
> L178: `AGENT_MODE=rule`（默认）为**本地确定性推理**：同一问题在相同数据下必然得到同一结论，
> L180: 接入大模型时改为 `llm` 并补齐 provider 配置即可，编排层无需改动。

## 星数曲线

```mermaid
xychart-beta
    title "huichengh/smartpark-ai-prototype 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-16", "2026-12-20", "2026-12-31"]
    y-axis "stars" 85 --> 96
    line [95, 88, 86, 86]
```

2026-12-01 95 → 2026-12-31 86（-9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `19f0262896a3` · [字段定义](../../DATASET.md)*
