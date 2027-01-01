# Sagargupta16/claude-cost-optimizer

⭐ 55 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Sagargupta16/claude-cost-optimizer) · [官网](https://sagargupta.online/claude-cost-optimizer/) · 个人维护

**为 Claude Code 用户评测配置并核算近30天用量成本的工具集**

面向 Claude Code 用户的成本核算与配置评测工具集：claude-rate 脚本在本地读取转录，按七类标准打分、按官方价格拆分缓存读写与输出的费用占比；cost-mode 以插件/skill 形式注入简短回答、模型路由与会话管理等规则；另含带美元上限的 budget hooks、缓存感知计算器、公开仓库网页分析器与 12 篇指南。亦可通过 npx 安装到 Grok Build、GitHub Copilot、Gemini CLI 等 agent。需 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- claude-rate 一条命令完成配置评分（7 类，A+–F）与近 30 天用量计费拆分
- cost-mode skill 提供简短回答、模型路由、/compact 与 /clear 会话建议等五组规则
- budget hooks 提供美元上限、缓存警告与构建输出精简
- 本地读取转录，不上传数据；另提供三个浏览器端网页工具

## 适用场景

- 核算我近 30 天 Claude Code 用量的费用构成与缓存命中率
- 给项目配置打分并获取可粘贴的修复建议
- 在会话中让模型自动建议更便宜的模型或 CLI 命令
- 为团队仓库设置美元预算上限的 hooks

## 场景标签

 · 领域:开发者工具/LLM 成本管理

## 证据(README 行号)

> L11: See what your Claude Code sessions cost and where the money goes, then change what costs most. A grader for your se
> L58: `claude-rate` is one Python file that runs on your machine: no signup, no install, no upload. Python 3.10 or later 
> L103: The local rater works on private and uncommitted repos and inspects things the web analyzer can't reach: `settings

## 星数曲线

```mermaid
xychart-beta
    title "Sagargupta16/claude-cost-optimizer 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-14", "2026-12-25", "2026-12-26", "2027-01-01"]
    y-axis "stars" 48 --> 56
    line [49, 50, 51, 52, 53, 54, 55, 55]
```

2026-12-03 49 → 2027-01-01 55（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `ecb5573db018` · [字段定义](../../DATASET.md)*
