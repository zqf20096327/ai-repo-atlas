# liuyanghejerry/Clausura

⭐ 205 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/liuyanghejerry/Clausura) · 个人维护 · 中文 README

**面向 CI/CD 流水线的 LLM agent 门禁 CLI 工具**

Clausura 是为 CI/CD 流水线设计的 CLI 工具：对代码库运行有界的 LLM agent 任务，抽取结构化发现（findings），按确定性门禁规则评估，并以退出码 0/1/2/3 与 SARIF v2.1.0 输出 pass/fail 信号，过程无人工介入。支持 OpenAI 兼容、Anthropic 兼容与自定义三类 LLM 后端，通过 max_iterations、token 预算等约束运行边界，缺省 fail-closed；支持社区 Markdown skill 文件作为审查提示，提供发现验证（决策模型或 LLM-as-a-Judge）、快照检查点与多模型评测矩阵。Rust 编写，分发为静态单二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性门禁：LLM 找问题，规则引擎裁决，输出退出码 + SARIF v2.1.0
- 运行边界控制：max_iterations、timeout_secs、token_budget，缺省 fail-closed
- 三类 LLM 后端：OpenAI 兼容、Anthropic 原生 Messages API、自定义认证头
- 社区 skill 文件复用 + 渐进式披露以节省 token 预算

## 适用场景

- 在 PR 合并前做代码审查门禁，按阈值决定流水线是否失败
- 跨仓库强制执行编码规范与架构合规检查
- 扫描源码校验 i18n 词条覆盖与翻译完整性
- 对多个模型运行同一评测场景并生成对比报告

## 场景标签

`代码审查` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L11: Clausura is a platform-agnostic agent CLI tool built for CI/CD pipelines. It runs bounded LLM agent tasks against y
> L13: **Key philosophy: closed-loop execution with deterministic gating.** The LLM finds issues. The rule engine decides 
> L82: Clausura supports three vendor categories out of the box:

## 星数曲线

```mermaid
xychart-beta
    title "liuyanghejerry/Clausura 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-07"]
    y-axis "stars" 203 --> 206
    line [204, 205, 205]
```

2026-11-07 204 → 2026-12-07 205（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d7cd5d012741` · [字段定义](../../DATASET.md)*
