# Forgesaroj/prompt-cache-lab

⭐ 10 · JavaScript · MIT · 推送 2026-09-20 · [GitHub](https://github.com/Forgesaroj/prompt-cache-lab) · 个人维护

**浏览器端 LLM 提示缓存成本计算器，评估缓存是否划算**

一个本地运行的 LLM 提示缓存计算器：在浏览器中对缓存与非缓存工作负载建模，输入包括可复用上下文、动态输入、输出、缓存创建/刷新、缓存读取次数，输出节省金额与收支平衡的复用次数。所有 token 数量与费率可编辑，内置带官方文档链接与核验日期的 Claude/OpenAI 费率预设；场景 URL 仅含数字，不含提示词或密钥，无后端与追踪。Gemini 预设因按小时存储计费无法在四费率模型中表示而暂缓。提供 npm 库供编程调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 缓存/非缓存工作负载对比与收支平衡复用次数计算
- 费率预设链接官方文档并记录核验日期
- 无后端、无追踪，计算与状态序列化全部本地运行
- 提供 npm 包（calculateScenario / getPreset）供库方式调用

## 适用场景

- 评估提示缓存在我的工作负载下能否节省成本
- 计算需要多少次复用才能摊平缓存写入费用
- 预算前核对官方定价并自行编辑费率

## 场景标签

 · 领域:LLM 基础设施/成本分析

## 证据(README 行号)

> L7: Prompt Cache Lab is a privacy-friendly, provider-neutral calculator for comparing cached and uncached LLM workloads.
> L20: ## Library use

## 星数曲线

```mermaid
xychart-beta
    title "Forgesaroj/prompt-cache-lab 星数(近 3 点)"
    x-axis ["2026-10-18", "2026-12-18", "2026-12-26"]
    y-axis "stars" 8 --> 11
    line [9, 10, 10]
```

2026-10-18 9 → 2026-12-26 10（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d456c1ac8cad` · [字段定义](../../DATASET.md)*
