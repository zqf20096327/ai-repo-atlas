# SyntheticAutonomicMind/CLIO

⭐ 235 · Perl · GPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/SyntheticAutonomicMind/CLIO) · 个人维护

**终端内运行的 AI 编码 agent，支持 24 家模型提供商**

基于 Perl 的终端 AI 开发 agent 与可扩展 agent harness：给一个任务后自动调查代码库、提出计划、经批准后实现、运行测试并提交 git。提供 9 个默认工具（文件操作、版本控制、shell 执行、记忆、web 等），支持跨会话长期记忆、多 agent 并行协调（Unix socket 消息总线）、SSH 远程部署到机器集群。依赖 Perl 5.32+ 与标准 Unix 工具，无需 CPAN/pip/npm 外部依赖；内置密钥脱敏、路径授权、风险分级、沙箱与 Docker 容器隔离等安全层。代码 GPL-3.0-only，文档 CC-BY-NC-SA-4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 24 家 AI 提供商，含 GitHub Copilot、OpenAI、Anthropic、Gemini、DeepSeek、llama.cpp、LM Studio 本地模型，及任意 OpenAI 兼容端点
- 任务中断后可在下次会话恢复，长期记忆存储发现与代码模式
- 子 agent 带文件与 git 锁并行工作，经消息总线通信
- 六层安全模型：密钥脱敏、命令风险分级、路径授权、Unicode 注入过滤、沙箱、容器隔离

## 适用场景

- 在终端里让 AI 完成找 bug、修复、补测试到提交的完整流程
- 用本地模型（llama.cpp/LM Studio）保持编码交互在本机进行
- 多台机器 SSH 部署后并行分发任务并回收结果
- 多个 agent 同时在同一仓库工作而不互相冲突

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A terminal-native AI development agent and extensible agent harness. The model does the reasoning - CLIO provides 
> L11: CLIO is a Perl-based agent harness that works anywhere Perl runs. No CPAN, no pip, no npm - just core Perl and stan

## 星数曲线

```mermaid
xychart-beta
    title "SyntheticAutonomicMind/CLIO 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-19", "2026-12-06", "2026-12-08"]
    y-axis "stars" 231 --> 236
    line [232, 233, 234, 235, 235]
```

2026-11-08 232 → 2026-12-08 235（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6b20b9be25a0` · [字段定义](../../DATASET.md)*
