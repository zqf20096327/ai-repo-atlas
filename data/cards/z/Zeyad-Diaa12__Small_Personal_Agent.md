# Zeyad-Diaa12/Small_Personal_Agent

⭐ 6 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Zeyad-Diaa12/Small_Personal_Agent) · [官网](https://github.com/Zeyad-Diaa12/Small_Personal_Agent/releases) · 个人维护

**本地优先的桌面 AI 个人代理，用小模型执行任务与控制电脑**

运行在用户自己电脑上的开源个人 AI 代理：以自然语言下达任务后规划步骤，经用户批准后调用工具执行，包括文件整理、网页搜索、操作应用窗口、填写表单等，并支持通过 MCP 接入外部工具与 Agent Skills 格式的技能。默认通过 llama.cpp 在本地运行小型语言模型，云端模型默认关闭。带像素风桌面伴侣形象实时反映代理状态，提供审批卡片、审计日志、文件变更回滚与全局停止键。当前仅支持 Windows 11 x64，处于开发者预览阶段，安装包未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地优先：默认 llama.cpp 在本机运行小模型，8 GB 内存、无显卡可运行
- 通过 MCP 接入本地/远程工具，密钥存于加密存储
- 安全机制：审批卡片、最小权限、活动日志、文件变更一键回滚与停止键
- 像素风桌面伴侣，动画由代理真实事件驱动

## 适用场景

- 让 AI 代理替我整理本地文件与执行日常任务
- 在不出本机数据的前提下使用桌面 AI 助手
- 通过 MCP 把自己的工具接入个人代理
- 让代理代我浏览网页并填写表单

## 场景标签

`AI 助手` `GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L24: SPA is a personal AI agent that runs on your own computer. You ask in plain language; SPA works
> L214: only events the core really sent. Models run through **llama.cpp** on your machine.
> L105: |You turn on a cloud model|Your chat goes to the provider you chose: OpenRouter, or OpenAI through your ChatGPT pl

## 星数曲线

```mermaid
xychart-beta
    title "Zeyad-Diaa12/Small_Personal_Agent 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-15", "2026-12-26"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-09 3 → 2026-12-26 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `5a90dfb933f8` · [字段定义](../../DATASET.md)*
