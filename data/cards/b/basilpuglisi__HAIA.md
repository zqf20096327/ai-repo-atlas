# basilpuglisi/HAIA

⭐ 46 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/basilpuglisi/HAIA) · [官网](https://basilpuglisi.com) · 个人维护

**多 AI 工作流的治理基础设施：分发、审计与人审检查点**

GOPEL 规范（v1.5）的参考实现（代码 v0.6.1），定位为多 AI 工作流的治理层：通过 API 向多个 AI 平台分发相同提示词，原样收集响应并交由外部 Navigator 综合，全程写入防篡改审计日志，在预配置检查点暂停等待人类仲裁，并输出治理指标。框架声明自身非认知性——不做内容评估、过滤或排序，以缩小攻击面；Navigator 综合与策略制定均在框架之外，由人类或治理权威配置。提供三种代理运行模型（从全自动单检查点到全人工）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 七种确定性操作：分发、收集、路由、日志等，不做内容评估
- 防篡改审计日志与检查点人工仲裁机制（CBG v5.0）
- 三种代理运行模型对应不同风险等级的工作流
- 附四项规范扩展（CICE/CPE/后量子密码修正案/CAIPR）

## 适用场景

- 高风险决策（就业、信贷、医疗）中要求每个环节人工审批
- 向多个 AI 平台分发相同提示词并交叉验证输出一致性
- 对多 AI 工作流留存可审计的治理记录

## 场景标签

`多智能体` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L23: The HAIA Agent Framework is governance infrastructure for multi-AI workflows. It is the software implementation of 
> L25: The framework dispatches identical prompts to multiple AI platforms, collects responses (originals preserved verbat

## 星数曲线

```mermaid
xychart-beta
    title "basilpuglisi/HAIA 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 45 --> 47
    line [46, 46]
```

2026-12-03 46 → 2027-01-01 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `3662b67fac53` · [字段定义](../../DATASET.md)*
