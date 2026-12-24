# SyntheticAutonomicMind/CLIO

⭐ 235 · Perl · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/SyntheticAutonomicMind/CLIO) · 个人维护

**终端里的纯 Perl AI 编程 agent：接多模型完成任务闭环**

以 Perl 编写的终端原生 AI 开发 agent 与 agent 运行框架：给定任务后检索代码库、提出计划、经批准后实现、运行测试并提交，支持任意按键中断与跨会话恢复。内置 9 个默认工具（文件操作、git、shell、记忆、Web 等）与长期记忆、多 agent 协调、六层安全机制（密钥脱敏、路径授权、沙箱、容器隔离）。仅依赖核心 Perl 5.32+ 与标准 Unix 工具，无 CPAN/pip/npm 外部依赖，支持 25 个 AI 提供商及任意 OpenAI 兼容端点。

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

- 任务端到端执行：调查、计划、实现、测试、提交，可中断并跨会话恢复
- 支持 25 个 AI 提供商与任意 OpenAI 兼容端点，含 llama.cpp/LM Studio 本地模型
- 9 个默认工具 + MCP/插件动态加载，子 agent 经 Unix socket 消息总线协调
- 六层安全机制：密钥脱敏、路径授权、风险分级、OS 沙箱、容器隔离

## 适用场景

- 在终端中让 AI agent 修复 bug、补回归测试并跑测试
- 本地模型后端下保持代码与上下文不出本机
- 多台机器并行部署 agent 任务并回收结果

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A terminal-native AI development agent and extensible agent harness. The model does the reasoning - CLIO provides 
> L11: CLIO is a Perl-based agent harness that works anywhere Perl runs. No CPAN, no pip, no npm - just core Perl and stan

## 星数曲线

```mermaid
xychart-beta
    title "SyntheticAutonomicMind/CLIO 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-06", "2026-12-24"]
    y-axis "stars" 233 --> 236
    line [234, 235, 235]
```

2026-11-25 234 → 2026-12-24 235（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `69ff0ea0d239` · [字段定义](../../DATASET.md)*
