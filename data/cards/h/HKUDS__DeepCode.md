# HKUDS/DeepCode

⭐ 16,923 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/HKUDS/DeepCode) · [官网](http://arxiv.org/abs/2512.07921) · 组织维护 · 中文 README

**面向真实工程任务的开源多智能体 Coding Agent**

DeepCode 是一个开源 Coding Agent：给定简单改动或数十步的目标后，可理解项目、编辑代码、运行命令与测试、验证结果，并在中断、重启或模型切换后继续工作。核心机制包括经检查清单与独立审查者验证的完成判定、上下文压缩与自动停止的 Goal 执行、由本地后台服务持久化的会话与批准记录。提供 TUI、Desktop、Web 与 headless 四种客户端，共享同一本地服务；支持 14 个内置 provider 模板与自定义 OpenAI/Anthropic 兼容端点；自进化（Self-evolution）为规划中功能，尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 3.8 天,年发版 12,33 位贡献者
- 涨星:近 1 天 **+9**(自 20261016 起算)
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- Goal 完成需通过运行检查清单与可选独立审查者的证据验证
- TUI/Desktop/Web/headless 四客户端共享同一本地服务与会话状态
- 14 个内置 provider 模板及自定义 OpenAI/Anthropic 兼容端点
- MCP 客户端与服务端支持（stdio/SSE/Streamable HTTP，OAuth 登录）

## 适用场景

- 让 Agent 在真实仓库中完成多步骤修改并跑测试验证
- 在终端、浏览器与桌面端之间续接同一个编码会话
- 用脚本或 CI 以 headless 方式执行一次性任务或长目标

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L68: DeepCode is an open-source Coding Agent for real software engineering. Give it
> L29: DeepCode provides TUI, Desktop, and Web clients over one shared local service.
> L115: - **Any model.** Use any of 14 built-in providers, your own OpenAI- or

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/DeepCode 星数(近 24 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 16838 --> 16930
    line [16845, 16849, 16851, 16853, 16857, 16859, 16860, 16859, 16869, 16872, 16876, 16878, 16881, 16885, 16889, 16890, 16888, 16889, 16894, 16897, 16912, 16916, 16920, 16923]
```

2026-11-15 16,845 → 2026-12-14 16,923（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `7bbce2c2ac3b` · [字段定义](../../DATASET.md)*
