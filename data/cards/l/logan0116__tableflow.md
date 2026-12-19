# logan0116/tableflow

⭐ 4 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/logan0116/tableflow) · 个人维护 · 中文 README

**面向 AI Agent 协作的研发治理看板：人只读、Agent 写**

以 FastAPI + SQLite + React 实现的单容器自托管看板，承载版本、规格、变更单、测试用例、执行与缺陷六张表；版本能否发布由六节点串行闸门的计算字段判定。所有写入走 /api/agent/* 统一入口，按 X-API-Key 识别调用者并落审计，人通过只读界面查看。附带 9 个 tf-* Agent 技能封装登记需求、推进节点、回写结果等动作。默认按内网单机设计，无内置账号体系，只读接口不鉴权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六节点串行发布闸门由计算字段求值，禁止人工覆盖
- 统一写入口 /api/agent/*，每次写入携带调用方身份并落审计
- API key 只存 SHA-256，明文仅签发时显示一次
- 9 个 tf-* Agent 技能封装需求登记、节点推进与发布判定

## 适用场景

- 让 AI Agent 代替人登记需求、推进开发与测试节点
- 团队希望版本发布条件可核验、不被人工直接改写
- 需要审计 Agent 在研发流程中的每次写入记录

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6: **面向AI Agent的研发看板：人只读，Agent写，发布闸门由计算字段算出来。**
> L131: `skills/` 下 9 个技能把流程封装成可调用的动作（Claude Code / DSH 等 Agent 可直接加载）：

## 星数曲线

```mermaid
xychart-beta
    title "logan0116/tableflow 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-19"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-09 3 → 2026-12-19 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `c23e1924e69d` · [字段定义](../../DATASET.md)*
