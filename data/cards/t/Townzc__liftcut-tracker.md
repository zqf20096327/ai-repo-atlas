# Townzc/liftcut-tracker

⭐ 67 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Townzc/liftcut-tracker) · [官网](https://www.liftcuttracker.com/) · 个人维护 · 中文 README

**开源健身追踪应用：训练/饮食/身体数据记录，AI 生成计划需确认**

基于 Next.js + TypeScript + Supabase 的双语健身应用，覆盖训练记录、饮食日志、身体测量趋势、PDF 导出与本地访客模式。AI 层将模型输出视为不可信结构化数据：计划经提取、规范化、严格校验、可编辑预览，用户确认后才保存；模型无写入工具，API key 仅存服务端。支持 DeepSeek、通用 OpenAI 兼容与本地 vLLM 三种 provider 模式，另含无 GPU 依赖的 Python agent 研究实验室与 LoRA 研究资产。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 结构化 AI 计划流：校验→预览→编辑→确认保存，模型仅起草无写入工具
- DeepSeek / OpenAI 兼容 / 本地 vLLM 三种 provider 模式
- 本地优先访客模式，登录后可迁移数据至 Supabase
- 无依赖 Python AgentLab：30 开发用例、8 个类型化工具、轨迹可回放

## 适用场景

- 记录训练、饮食与身体数据并查看趋势
- 用 AI 生成训练/营养计划并在确认后保存
- 离线记录数据，联网后同步
- 研究工具调用 agent 的结构化输出可靠性

## 场景标签

 · 领域:健康健身/生活工具

## 证据(README 行号)

> L25: LiftCut brings workout completion, exercise performance, food logs, body trends, and AI-generated plans into one bi
> L61: - public bilingual `/demo` with body-area filters, six starter movements, regressions, cues, and safety boundaries;
> L66: - DeepSeek, generic OpenAI-compatible, and local vLLM provider modes;

## 星数曲线

```mermaid
xychart-beta
    title "Townzc/liftcut-tracker 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-16", "2026-12-22"]
    y-axis "stars" 65 --> 92
    line [90, 67, 67]
```

2026-11-23 90 → 2026-12-22 67（-23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `97843ff891a6` · [字段定义](../../DATASET.md)*
