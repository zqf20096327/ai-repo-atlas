# ctala/ai-benchmarks-alternativos

⭐ 15 · HTML · MIT · 推送 2026-12-27 · [GitHub](https://github.com/ctala/ai-benchmarks-alternativos) · [官网](https://benchmarks.cristiantala.com) · 个人维护

**西班牙语 LLM 基准榜单：帮创业者按质价比选模型**

面向西语创业者的开放模型基准，围绕推理、编码、内容/营销、Agent/运营四类任务评测模型；质量分采用绝对 0-10 标度，价格与延迟单列不入分，z-score 参考按版本冻结。使用 Phi-4 作为 LLM-as-Judge（经 OpenRouter 调用，vLLM FP16 部署），另设长多轮 Agent 套件与凭据泄露测试，排名门槛为 50 runs。提供交互式计算器按自定义权重筛选模型；README 声明其不替代学术基准，仅作补充。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 质量、成本、速度、长上下文、Agent 多轮、凭据泄露各维度独立计分
- Phi-4 独立评审（经 OpenRouter），声明零利益冲突
- 244 个模型编目，193 个模型 ≥20 runs，186 tests/31 suites
- 交互式计算器支持预算、任务、上下文等过滤器与滑块权重

## 适用场景

- 为 N8N/Hermes 上的业务 Agent 挑选模型
- 按月预算与调用量筛选性价比模型
- 查询模型在西班牙语场景与 Agent 长任务中的实测表现

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: > 📍 **Qué es este benchmark (y qué NO es)**: este benchmark **NO sustituye** a los benchmarks académicos validados (
> L11: Benchmark de modelos AI para emprendedores y equipos que usan agentes (N8N, Hermes). Evalua modelos en los 4 pilare

## 星数曲线

```mermaid
xychart-beta
    title "ctala/ai-benchmarks-alternativos 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-11-30 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 low · 依据 README sha `f7939106177a` · [字段定义](../../DATASET.md)*
