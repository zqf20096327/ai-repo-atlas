# ChangenYang/Campus-Patrol-Agent

⭐ 3 · JavaScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/ChangenYang/Campus-Patrol-Agent) · 个人维护 · 中文 README

**面向校园夜间安防巡检的人机摄协同多模态 Agent 全栈实现**

以「LLM 语义编排 × 确定性规则硬防线」双核解耦架构构建的校园巡检 Agent：Gemini Function Calling 编排 7 个标准工具，后端以 R01–R07 确定性规则与 FSM 拦截越权、越界与重复派单；感知层采用 ACSR RGB-D/RGB-T 多模态推理，规则过滤仅向 LLM 发送结构化摘要以降低 Token 成本。提供深/浅双主题 Three.js 3D 数字孪生大屏、保安手机端核实关单与 T01–T07 自动化验收。面向智慧校园巡检教学科研场景；无 API Key 或 GPU 时自动降级至 rule_fallback 与门控回放模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Gemini Function Calling 编排 7 个标准工具 + R01–R07 确定性规则/FSM 硬拦截
- ACSR RGB-D/RGB-T 多模态感知与三级 Token 漏斗过滤
- 深/浅双主题 Three.js 3D 数字孪生大屏与全链路 trace_id 审计
- 无 Key/无 GPU 自动降级为 rule_fallback，克隆即可跑通 T01–T07 验收

## 适用场景

- 校园夜间安防与实验室巡检的异常事件建单与派发
- 为 Agent 工程教学演示 LLM 与确定性护栏的边界划分
- 局域网内保安手机端接单并完成授权核实关单

## 场景标签

`多模态` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L20: **Campus-Patrol-Agent** 是一套面向智慧校园教学科研综合楼夜间安防与实验室巡检场景构建的 **人—机—摄协同多模态智能体（Agent）全栈开源实现**。
> L26: |**双核解耦编排**|**Gemini 原生 Function Calling** 编排 7 个标准工具 + 后端 **R01–R07 确定性规则/FSM** 硬拦截|大模型专注理解与编排；质量门控、几何越界、电量锁与授权关单 
> L27: |**三级 Token 漏斗**|端/边侧 **ACSR RGB-D / RGB-T 多模态感知** + R01–R03 规则过滤 >99% 正常与重复帧|仅在真实夜间异常触发时向 LLM 发送结构化 JSON 摘要（不喂逐帧视频

## 星数曲线

```mermaid
xychart-beta
    title "ChangenYang/Campus-Patrol-Agent 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `1d60ebe50e21` · [字段定义](../../DATASET.md)*
