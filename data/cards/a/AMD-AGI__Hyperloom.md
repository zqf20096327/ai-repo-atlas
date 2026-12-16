# AMD-AGI/Hyperloom

⭐ 314 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/AMD-AGI/Hyperloom) · [官网](https://rocm.docs.amd.com/projects/hyperloom) · 组织维护

**AMD GPU 上自动优化 LLM 推理负载的多智能体工具**

ROCm Hyperloom 是一个多智能体优化框架：对 AMD Instinct/Radeon GPU 上的推理负载进行剖析，在服务配置、框架源码与 GPU kernel 层面搜索优化候选，端到端验证后把结果写入配方知识库。支持文本生成、图像生成与自定义流水线，运行于 vLLM、SGLang、xDiT。基准测试由工具箱执行，候选必须通过噪声阈值与准确性门控才能保留。MIT 许可，提供 CLI 入口与平台调优审计脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多智能体会话循环：PRELUDE→EXPLORE→FINAL→CLOSE，分支树并行搜索
- 配方知识库跨会话热启动，按模型/硬件/框架/精度匹配
- 测量驱动的保留规则：预测增益不生效，须复测并过准确性门控
- 截至 2026-12-02 有 62 项优化合入 vLLM/SGLang 上游

## 适用场景

- 为新模型或新代 GPU 自动搜索推理服务配置与 kernel 优化
- 在 AMD Instinct 集群上复用历史会话配方加速调优
- 审计宿主 CPU/BIOS 调优对基准结果的影响

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: **ROCm™ Hyperloom** is a multi-agent harness that autonomously optimizes inference
> L126: |Framework|SGLang, vLLM, xDiT|
> L129: |LLM backend|Claude, Codex, DeepSeek Harness (opt-in)|

## 星数曲线

```mermaid
xychart-beta
    title "AMD-AGI/Hyperloom 星数(近 21 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16"]
    y-axis "stars" 270 --> 318
    line [274, 276, 281, 282, 284, 287, 288, 289, 291, 292, 293, 295, 303, 302, 303, 304, 307, 308, 312, 313, 314]
```

2026-11-17 274 → 2026-12-16 314（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `c4c2251c2d85` · [字段定义](../../DATASET.md)*
