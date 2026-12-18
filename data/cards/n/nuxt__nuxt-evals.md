# nuxt/nuxt-evals

⭐ 55 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/nuxt/nuxt-evals) · [官网](https://nuxt.com/evals) · 组织维护

**测试 AI 模型 Nuxt 编码能力的评测集与运行框架**

基于 @vercel/agent-eval 的 Nuxt 编码任务评测仓库：每个 eval 是一个自包含 Nuxt 项目，提供有缺陷的初始代码让 agent 修复，用隐藏的 vitest 断言（EVAL.ts）判定结果。结果按指纹记忆化、检测答案泄露并标记无效，导出 agent-results.json 排行板并按 MODEL_PRICING 计算单次成本。配套部署在 Vercel 上的 agent 机器人按计划维护仪表板 issue、注册新模型并发布结果。评测需消耗 API 额度，由维护者勾选触发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 40+ 个模型的 Nuxt 编码任务评测实验配置（Claude/GPT/Gemini/DeepSeek/Kimi 等）
- 按文件与配置指纹记忆化结果，自动分类并重试基础设施失败
- 答案泄露检测：读取本仓库 evals 的运行被标记为 valid:false
- 导出包含每实验平均成本（avgCostUsd）的排行板

## 适用场景

- 评估某个模型修复 Nuxt 项目缺陷代码的能力
- 向仓库提交新 eval 或注册新模型的评测
- 查看已发布的各模型排行板与价格核对结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Agent evaluations for Nuxt coding tasks, powered by `@vercel/agent-eval`.
> L14: ## Running evals

## 星数曲线

```mermaid
xychart-beta
    title "nuxt/nuxt-evals 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-11-28", "2026-12-18"]
    y-axis "stars" 51 --> 56
    line [52, 54, 55, 55]
```

2026-11-19 52 → 2026-12-18 55（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `2eba4cb3107e` · [字段定义](../../DATASET.md)*
