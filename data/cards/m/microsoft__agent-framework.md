# microsoft/agent-framework

⭐ 172 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/microsoft/agent-framework) · [官网](https://aka.ms/agent-framework) · 组织维护

**用 Python/.NET/Go 构建与编排生产级 AI 多智能体工作流的框架**

微软推出的开源多语言智能体框架，覆盖从原型到生产的构建、编排与运行。提供图式工作流（顺序/并发/交接/群组协作）并支持检查点、流式输出、人在回路、时间回溯；内置中间件、OpenTelemetry 可观测性、YAML 声明式智能体、DevUI 开发调试界面与 Foundry 托管部署路径。支持多种 LLM 供应商接入，另含实验性 AF Labs 包（基准测试、强化学习）。Python 经 PyPI 安装，.NET 经 NuGet，Go SDK 在独立仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.4 天,年发版 100,296 位贡献者
- 涨星:近 1 天 **+26**(自 20261016 起算)
- 安装:pypi 包 `agent-framework` 月下载 189,927
- 平台:WINDOWS · 协议:—

## 能力要点

- 图式多智能体工作流：顺序/并发/交接/群组协作，含检查点与人在回路
- 内置 OpenTelemetry 分布式追踪与监控
- YAML 声明式智能体定义与 DevUI 调试界面
- Foundry 托管部署（新增 2 行代码即可托管）

## 适用场景

- 把单次调用的 agent 原型升级为带持久化与可观测性的生产系统
- 构建需要多智能体交接与群组协作的复杂工作流
- 在 Python 与 .NET 团队间保持一致的智能体开发架构
- 需要人工审批介入的自动化流程编排

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: Microsoft Agent Framework (MAF) is an open, multi-language framework for building **production-grade AI agents and 
> L42: - **Multiple Agent Provider Support**: Support for various LLM providers with more being added continuously

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/agent-framework 星数(近 28 点)"
    x-axis ["2026-10-21", "2026-10-22", "2026-10-23", "2026-10-24", "2026-10-25", "2026-10-26", "2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 0 --> 16194
    line [14210, 14248, 14273, 14295, 14304, 14313, 14328, 14342, 14363, 14374, 14391, 14418, 14476, 14304, 14589, 14623, 14636, 14655, 14664, 14677, 14693, 14714, 14726, 37, 106, 139, 164, 172]
```

2026-10-21 14,210 → 2026-12-06 172（-14,038）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `6843d7ce3303` · [字段定义](../../DATASET.md)*
