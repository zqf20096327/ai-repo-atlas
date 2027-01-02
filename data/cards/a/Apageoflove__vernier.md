# Apageoflove/vernier

⭐ 4 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Apageoflove/vernier) · 个人维护 · 中文 README

**面向 Windows 的本地编程工作台，按轮次审查 agent 运行**

VERNIER 是一款面向 Windows 的本地桌面编程工作台（Electron/Svelte），用于审查 agent 运行：按对话轮次查看命令输出与文件差异、选择性撤销改动、在任务图中做子代理分工、在 Console 查看工具调用与模型用量并可配置单价估算费用。模型接入 OpenAI 兼容接口、Anthropic、DeepSeek 与本机 Ollama，程序不附带模型与额度。提供 Windows/Linux 免安装包，也可用 Node.js 24 从源码运行；使用 Git 工作树与撤销功能需安装 Git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按对话轮次查看文件差异、命令输出，并选择性撤销改动
- 任务图分工，@subagent:debug / @subagent:review 指定角色
- Console 记录工具调用、执行结果与模型用量，可配置单价估算费用
- 接入 OpenAI 兼容接口、Anthropic、DeepSeek 与本机 Ollama

## 适用场景

- 审查 coding agent 产生的文件改动并挑选撤销
- 统计和分析各对话轮次的模型用量与费用
- 用子代理角色拆分排查与审查任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: VERNIER 是一款面向 Windows 的本地编程工作台。在同一个窗口里，你可以按对话轮次查看命令输出和文件差异，重新打开项目后继续上次的工作。
> L22: 可以接入 OpenAI 兼容接口、Anthropic、DeepSeek 和本机 Ollama。使用 Magpie 时，VERNIER 会从 `http://127.0.0.1:3425` 自动读取模型列表。
> L32: |运行记录|在 Console 中查看工具调用、执行结果和模型用量。配置单价后可估算缺少报价的请求。|

## 星数曲线

```mermaid
xychart-beta
    title "Apageoflove/vernier 星数(近 3 点)"
    x-axis ["2026-12-25", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-25 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `afe1b455d4d1` · [字段定义](../../DATASET.md)*
