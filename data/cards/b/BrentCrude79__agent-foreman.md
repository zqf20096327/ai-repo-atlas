# BrentCrude79/agent-foreman

⭐ 3 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/BrentCrude79/agent-foreman) · [官网](https://agentforeman.app) · 个人维护

**给编码代理做提交记账的 Go 工具：落地、测试、路由审查**

一个 Go 编写的单程序工具（命令名 foreman），围绕编码代理的提交做簿记：在 scratch worktree 中 cherry-pick 代理提交、构建/测试并输出不超过 40 行的判定；以基线对比区分新旧失败并单独重跑疑似 flaky 测试；通过 SSH 在多台机器上按槽位与文件队列运行测试套件；按风险等级把提交路由给配置的审查者（云端模型、包月或本地模型）并合并发现；提供本地符号/grep/可选嵌入重排的代码搜索。仅网络使用是指定主机的 SSH，无遥测。安装为预编译二进制或 go build 源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基线对比区分 known/flaky/NEW 失败，单独重跑失败测试
- SSH 多机分布式测试，按槽位与文件队列调度
- 按风险等级路由提交到多审查者并合并为一份 triage 文件
- 本地代码搜索（符号图、grep、可选嵌入+重排）减少代理 token 消耗

## 适用场景

- 自动化验证编码代理产生的提交并给出简短判定
- 利用闲置 SSH 机器并行跑测试套件
- 把高改动风险的提交交给外部模型做代码审查
- 在本地索引代码以减少代理搜索代码的开销

## 场景标签

`代码审查` `编码 Agent` `语义搜索` · 领域:编码与开发

## 证据(README 行号)

> L3: **Make your coding agent go further.** Agent Foreman does the bookkeeping
> L36: It is one Go program with subcommands. The product is called Agent Foreman; the
> L38: agent: Claude Code, Codex CLI or any agent that can run shell commands and edit

## 星数曲线

```mermaid
xychart-beta
    title "BrentCrude79/agent-foreman 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5f50133502d8` · [字段定义](../../DATASET.md)*
