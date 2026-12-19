# longevitywxz/OmniAgent

⭐ 51 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/longevitywxz/OmniAgent) · [官网](https://longevitywxz.github.io/OmniAgent/) · 个人维护 · 中文 README

**面向 AI agent 的证据核验工具：交付前核查报告数字与引用**

在 AI 生成报告交付前进行证据核验：将最终输出中的声明、引用与数字对照原始数据源检查，不匹配时阻止交付并可触发有界修复或转人工审查。提供 Python SDK（EvidenceVerifier/EvidenceGuard 可嵌入现有 agent）、本地 Studio 工作台、CLI、GitHub Actions PR 检查，以及浏览器 CSV 工具。核心检查本地运行、确定性、不依赖模型账户；对含糊表述与冲突来源需人工复核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 最终交付物级别的核验：草稿通过后最终引用被篡改仍可拦截
- EvidenceGuard 包装现有 agent，仅放行通过验证的结果
- 核心检查无需 API key、本地确定性运行，数据不出本机
- 接入 LangChain/LangGraph/Deep Agents/MCP/GitHub Actions 等多种路径

## 适用场景

- AI agent 每周报告发出前自动核对数字与引用出处
- 在 PR 上检查基准测试声明的真实性
- 把一次失败的核验转化为可回放的测试用例

## 场景标签

 · 领域:LLM 基础设施/agent 可靠性

## 证据(README 行号)

> L71: For an existing agent, use `EvidenceGuard.from_file(...)` and `guard.run(agent, task, max_retries=2)`. Deliver only
> L91: |Deep Agents, LangChain, LangGraph, OpenAI Agents SDK|Actual SDK runs with controlled responses|
> L119: 2. **Can I use my current agent?** Yes. The host can check final structured output and enforce a delivery decision

## 星数曲线

```mermaid
xychart-beta
    title "longevitywxz/OmniAgent 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 50 --> 52
    line [51, 51]
```

2026-12-18 51 → 2026-12-19 51（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `65f3a2b9fa30` · [字段定义](../../DATASET.md)*
