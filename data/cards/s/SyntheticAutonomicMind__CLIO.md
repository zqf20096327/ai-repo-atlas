# SyntheticAutonomicMind/CLIO

⭐ 235 · Perl · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/SyntheticAutonomicMind/CLIO) · 个人维护

**终端里的纯 Perl AI 编码 agent，端到端完成代码任务**

以 Perl 编写的终端 AI 编码 agent 与 agent harness，覆盖调研代码库、提出计划、经批准后实现、运行测试并提交 git 的完整流程，支持中断后续接会话。默认九个工具模块（文件读写/grep/语义搜索、git、shell、长期记忆、网页、todo、补丁等），跨会话记忆与多 agent 通过 Unix socket 消息总线协作。安全机制包括密钥脱敏、路径授权、Unicode 注入过滤、沙箱与 Docker 容器隔离。要求 Perl 5.32+ 与标准 Unix 工具，无外部 CPAN 依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 25 个 AI provider，含本地 llama.cpp/gufo/LM Studio 及任意 OpenAI 兼容端点
- 九个默认工具模块：文件操作、git、shell、记忆、web、todo、代码智能等
- 子 agent 并行协作：文件/git 锁 + Unix socket 消息总线
- 多层安全：密钥脱敏、风险分级 shell、路径授权、bubblewrap 沙箱与 Docker 隔离

## 适用场景

- 在终端里让 agent 修 bug、写回归测试并提交
- 让多台机器上的 agent 并行处理仓库任务
- 用本地模型后端在离线环境跑编码 agent

## 场景标签

`编码 Agent` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A terminal-native AI development agent and extensible agent harness. The model does the reasoning - CLIO provides 
> L11: CLIO is a Perl-based agent harness that works anywhere Perl runs. No CPAN, no pip, no npm - just core Perl and stan

## 星数曲线

```mermaid
xychart-beta
    title "SyntheticAutonomicMind/CLIO 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-06", "2027-01-02"]
    y-axis "stars" 233 --> 236
    line [234, 235, 235]
```

2026-12-04 234 → 2027-01-02 235（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `27bf348b5e55` · [字段定义](../../DATASET.md)*
