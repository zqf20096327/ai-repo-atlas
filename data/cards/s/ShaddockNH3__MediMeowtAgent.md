# ShaddockNH3/MediMeowtAgent

⭐ 32 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ShaddockNH3/MediMeowtAgent) · 个人维护 · 中文 README

**面向普通门诊候诊患者的多模态预问诊 Agent，生成可溯源 SOAP 病历草稿**

MedMind 基于 Vue 3.5 + FastAPI + gRPC + LangGraph 构建，覆盖隐私脱敏、多轮病情追问、急危红旗短路、错科分流与医生双栏溯源工作台。三层安全守卫（L1 确定性规则、可选本地 MediGuard-Mini 守卫、L3 语义复核）配合六条医学红线：不确诊、不开药、Plan 留白由医师签署。SOAP 条目强制绑定 evidence_refs 原话引用。Docker 一键部署，也可本地原生开发（Python≥3.12 + uv、Node.js≥20 + pnpm）。仅用于候诊预问诊辅助，不面向急诊流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LangGraph 双阶段状态机：动态追问轮数与终稿合成轮分离
- 三层守卫：0ms 规则 + 本地 4-bit MLX/vLLM 小模型 + 云端语义复核
- SOAP 条目强绑定 evidence_refs，Plan 栏留白由医师签署
- 外发前对姓名/手机号/身份证等 PII 脱敏，支持智谱/DeepSeek/Ollama/vLLM 多模型热配置

## 适用场景

- 患者在候诊期梳理症状，生成可逐条溯源的病历草稿
- 误挂普通门诊时触发急危红旗提示与急诊分流
- 医生在工作台点击引用高亮原始证据并签署 Plan
- 上传患处照片与化验单，自动计算指标趋势

## 场景标签

`RAG` `多模态` · 领域:知识与检索

## 证据(README 行号)

> L25: MedMind 是面向普通门诊预约与候诊阶段的多模态预问诊辅助系统，基于 Vue 3、FastAPI、gRPC/Protobuf 和 LangGraph 构建。它帮助患者在候诊期理清症状、生成可逐条溯源的 SOAP 病历草稿，并在
> L53: |**独立 AI 服务**|`ai-service/`|gRPC Server + LangGraph 双阶段状态机、12+1 科 `SKILL.md`、三层安全守卫与多模型网关|
> L60: 3. **可选 L2 前置分诊守卫**：接入本地 MediGuard-Mini（支持 `off / shadow / dept_only / assist` 热切换），在 `assist` 模式下可直接短路高危输入并绕过云端调用。

## 星数曲线

```mermaid
xychart-beta
    title "ShaddockNH3/MediMeowtAgent 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-28", "2027-01-02"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-12-17 31 → 2027-01-02 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `592409bcfbb2` · [字段定义](../../DATASET.md)*
