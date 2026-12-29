# ChloeVPin/Wat

⭐ 13 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ChloeVPin/Wat) · [官网](https://ohwat.vercel.app) · 个人维护

**终端命令失败时输入 wat，生成手绘修复面板并一键修复**

一个基于 Electron 的终端应用：命令失败后输入 `wat`，模型根据命令、退出码与输出尾部生成一张 OpenUI Lang 格式的手绘修复画面，任何修改都需二次点击确认，模型不获得 shell 权限。可作为独立终端（支持 zsh/bash/fish 钩子与浮动面板）安装，也可通过 hook 接入现有终端，另含长命令完成通知、可点击输出、标签页，以及拦截编码 agent 危险命令的 guard 功能。秘密发送前脱敏，文件内容不上传。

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

## 能力要点

- 模型生成手绘面板解释失败原因，仅按钮点击可触发 Mutation 工具
- 流式渲染时逐句校验，失败画面自动修复一轮后走安全兜底
- 破坏性操作先询问并具名（进程 PID、回收站、git 备份 ref），支持 Ctrl+Z 撤销
- guard 功能为 Claude Code 等编码 agent 添加 PreToolUse 拦截钩子

## 适用场景

- 命令报错时一键修复并顺便学习该命令的正确用法
- 在任意终端里输入 wat 诊断端口占用、磁盘空间等故障
- 给编码 agent 的 git push --force、rm -rf 等命令加一道确认闸门

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **A command fails. You type `wat`. One hand-drawn screen fixes it, with real buttons. Not a chat.**
> L127: 1. `wat` sends the model what failed: the command, its exit code, the last lines of output and a few
> L131: 3. `Query(...)` reads the machine; `Mutation(...)` names a typed tool, and only a button's action can

## 星数曲线

```mermaid
xychart-beta
    title "ChloeVPin/Wat 星数(近 7 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 3 --> 14
    line [4, 5, 8, 10, 12, 13, 13]
```

2026-12-14 4 → 2026-12-29 13（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `368d3297b4f8` · [字段定义](../../DATASET.md)*
