# ChrisVip001/Jeeves

⭐ 112 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/ChrisVip001/Jeeves) · [官网](https://github.com/ChrisVip001/Jeeves/releases) · 个人维护 · 中文 README

**本地优先个人助理：把模糊请求转为可验证的持久任务**

以对话驱动工作的个人助理系统：用自然语言接收非正式请求，将其转为明确任务并长期运行，交付带来源的对比、文件、测试代码或操作回执。核心机制包括按租户隔离的 Rust Runtime、Go 网关、26 个内置工具（15 常开、11 需开关）、MCP 连接器、FTS5 语义记忆库、任务审批回执与桌面窗口接管；以 `just local-up` 自托管或托管部署运行，发布由确定性 eval 门控。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 26 个内置工具（15 常开、11 需开关）并支持 MCP 服务器接入
- 任务回执记录每次运行中被批准或拒绝的操作
- FTS5 语义事实、带日期片段与程序性 Skills 的本地记忆
- 12 家 LLM 提供商预适配，含本地 Ollama，支持热切换模型配置

## 适用场景

- 在对话中布置可跨天运行的长期任务并回看结果
- 让助理监控比价结果并从手机调整阈值
- 通过审批卡片管理日历、邮件与飞书业务操作
- 用可复放 eval 验证助理回答质量后发布

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: Tell Jeeves what you need in your own words. It can answer a quick question, compare current prices, improve a progr
> L57: - **Act**: 26 built-in tools (15 always on, 11 behind switches) plus MCP servers (docs/configuration.md)
> L99: Twelve LLM providers are pre-adapted (`jeeves-provider`), including local Ollama. `<home>/models-catalog.json` patc

## 星数曲线

```mermaid
xychart-beta
    title "ChrisVip001/Jeeves 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-05"]
    y-axis "stars" 45 --> 118
    line [112, 94, 51, 53, 59, 65, 102, 111, 112, 112]
```

2026-11-19 112 → 2026-12-05 112（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `effc3e2a8772` · [字段定义](../../DATASET.md)*
