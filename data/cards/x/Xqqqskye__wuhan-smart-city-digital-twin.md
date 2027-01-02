# Xqqqskye/wuhan-smart-city-digital-twin

⭐ 49 · Python · 推送 2026-12-23 · [GitHub](https://github.com/Xqqqskye/wuhan-smart-city-digital-twin) · 个人维护 · 中文 README

**武汉 3D 数字孪生多智能体平台：B 端选址与出行决策**

以自研 Python Supervisor StateGraph（1+4+1 多智能体）编排出行决策、地图探索、城市情报、多日行程与空间选址投资精算五类专家，共享 5 表时空混合 RAG（1,184 条武汉实体）、SQLite 分层记忆、Rubric 反思与接地护栏、HITL 审批回滚。前端为 Vue 3 + Mapbox 3D 数字孪生，边缘侧 Node.js 网关，另提供 Streamable HTTP MCP Server 与 OpenTelemetry 追踪。面向 B 端商业选址/超充站投资决策与智慧出行用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 StateGraph 编排 1 主管 + 5 专家 + 1 共享质检反思智能体
- 5 表时空混合 RAG + FTS5 BM25 与向量 RRF 融合检索
- B 端选址：确定性三档 ROI 计算、三态无解门控与 HITL 踏勘审批
- 标准 Streamable HTTP MCP Server（10 Tools / 9 Resources / 1 Prompt）

## 适用场景

- 评估武汉超充站/茶饮咖啡店的选址与回本周期
- 多约束出行比价与多日行程规划
- 在 3D 数字孪生地图上做片区探索与等时圈分析
- 通过 MCP 协议接入武汉城市数据工具

## 场景标签

`多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L10: > **一句话定位**：面向武汉市 **B 端商业选址 / 新能源超充站投资决策** 与智慧出行的 **WebGIS 3D 数字孪生 + 统一多智能体编排平台**。
> L11: > 系统将 **1 个主管编排智能体 + 5 个领域专家（含 B 端空间选址与投资精算专家）+ 1 个共享质检反思智能体** 收口到同一套自研持久化 Python `StateGraph` 运行时，共享 **5 表时空混合 RAG
> L63: |意图理解、口语追问、多轮自然语言组织、行程骨架创意、Reflexion 改写|**LLM（Qwen-Plus）**|擅长开放语义归纳、偏好理解与表达组织|

## 星数曲线

```mermaid
xychart-beta
    title "Xqqqskye/wuhan-smart-city-digital-twin 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-27", "2027-01-02"]
    y-axis "stars" 48 --> 51
    line [50, 49, 49]
```

2026-12-21 50 → 2027-01-02 49（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ea92206e89e3` · [字段定义](../../DATASET.md)*
