# HKUDS/DeepCode

⭐ 16,935 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/HKUDS/DeepCode) · [官网](http://arxiv.org/abs/2512.07921) · 组织维护 · 中文 README

**开源编码 agent：编辑代码、跑测试并恢复中断任务**

由 HKUDS 维护的开源编码 agent，提供 TUI、Web、Desktop 与脚本/CI 四种客户端，共享一个本地后台服务。核心机制包括：Goal 持久化（跨重启与压缩保留任务）、结果验证（运行确认的检查并支持独立 reviewer）、上下文压缩、会话与审批跨客户端延续、工具权限与沙箱、MCP 服务器接入与本地插件、14 种 provider 模板及本地模型支持。始于 Paper2Code 多 agent 工作流。需 Python 3.12+ 与支持工具调用的模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 3.8 天,年发版 12,33 位贡献者
- 涨星:近 1 天 **+9**(自 20261016 起算)
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 四种客户端（CLI/Web/Desktop/脚本）共享会话、模型、Skills 与权限
- Goal 验证机制：运行确认检查、独立 reviewer、超时自动停止
- 工具权限分级（Ask/Read only/Full access）与 shell 命令沙箱
- 支持 14 种 provider 模板、自定义端点与本地模型

## 适用场景

- 在终端对仓库下达长任务并跨会话续跑
- 在浏览器审查 agent 产生的 diff、测试与检查结果
- 通过脚本/CI 执行单轮任务或长时间目标
- 把论文与技术文档转为代码（Paper2Code）

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L8: An open-source coding agent that edits code, runs tests and resumes interrupted tasks.
> L171: uv tool install --python 3.12 deepcode-hku
> L254: DeepCode began with **Paper2Code**, a multi-agent workflow that turns papers

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/DeepCode 星数(近 25 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 16843 --> 16943
    line [16851, 16853, 16857, 16859, 16860, 16859, 16869, 16872, 16876, 16878, 16881, 16885, 16889, 16890, 16888, 16889, 16894, 16897, 16912, 16916, 16920, 16923, 16928, 16929, 16935]
```

2026-11-19 16,851 → 2026-12-18 16,935（+84）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0e4f82ef8417` · [字段定义](../../DATASET.md)*
