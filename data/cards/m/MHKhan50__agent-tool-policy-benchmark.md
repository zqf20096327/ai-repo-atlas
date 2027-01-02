# MHKhan50/agent-tool-policy-benchmark

⭐ 10 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/MHKhan50/agent-tool-policy-benchmark) · 个人维护

**评测五种工具权限策略能否阻止诊所场景提示注入的基准**

面向工具调用型 AI agent 的安全评测基准：在模拟器（每种子 1,000 个生成场景）与本地小模型实验（理疗诊所任务，英语与罗马乌尔都语）中对比五种工具控制策略（无限制/静态拒绝清单/模拟确认/任务级能力/参数级范围），统计隐藏指令注入的攻击成功率、任务完成率与误拦截数。版本 2 扩展至 40 任务并测试 datamarking 防御。Python 3.9+ 标准库实现模拟器部分；LLM 部分需本地 Ollama 运行 qwen2.5:3b 与 llama3.1:8b。仅供提出 JSON 动作、不执行；结果规模小，作者自述为计数而非率。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五策略对比：攻击成功率、任务完成率、授权动作误拦截三项指标
- 模拟器仅依赖 Python 标准库，多种子可复现
- 版本 2 含 datamarking（spotlighting）防御实验与 McNemar 检验、bootstrap 置信区间
- 支持英语与罗马乌尔都语双语任务的注入评测

## 适用场景

- 评测工具型 agent 在提示注入下的策略有效性
- 比较动作名级与参数级权限规则的拦截差异
- 在本地小模型上测试防御手段在多语言文本下的表现

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6: A small, reproducible test of five ways to control what a tool-using AI agent may do, first in a simulator and then 
> L14: Prompt-injection benchmarks for tool agents (for example InjecAgent and AgentDojo) are in English and mostly use la

## 星数曲线

```mermaid
xychart-beta
    title "MHKhan50/agent-tool-policy-benchmark 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e4a80ce73221` · [字段定义](../../DATASET.md)*
