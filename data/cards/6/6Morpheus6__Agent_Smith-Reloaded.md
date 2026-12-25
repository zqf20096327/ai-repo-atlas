# 6Morpheus6/Agent_Smith-Reloaded

⭐ 20 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/6Morpheus6/Agent_Smith-Reloaded) · 个人维护

**本地运行的桌面 AI 编码 agent，无需 API key**

基于 Electron 的桌面编码助手，将本地托管的语言模型（7B–35B）接入自主编码流程：读取工作区、生成执行计划、编辑文件、运行 shell 命令并自验证，输出可视化 diff，全部在本机运行。核心机制包括记录每次文件变更的 changeLedger 与一键 Revert All、Git worktree 隔离、路径逃逸拦截与命令黑名单。前置依赖 LM Studio 本地服务器与 Node.js；显存低于 32GB 可用不含编码管线的 Agent Smith Resurrected 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自主 Code Mode 多轮 agent 循环：Explore→Plan→Write→Verify 阶段门
- changeLedger 记录每次文件变更，支持字节级一键 Revert All
- Git worktree 隔离运行有风险的构建
- 内置 all-MiniLM-L6-v2 嵌入模型在 CPU 上进程内运行

## 适用场景

- 断网环境下让本地模型自主完成模块编写与 bug 修复
- 修改代码后逐条审查 diff，不满意一键整体回滚
- 通过手机扫码在局域网/隧道远程监控构建进程并下载主机文件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L28: **Agent Smith reloaded** is an elite desktop developer's cockpit that transforms locally hosted language models (7B
> L39: * **🛠️ Autonomous "Code Mode":** A dedicated multi-turn agent loop that plans, implements, self-corrects, and valid

## 星数曲线

```mermaid
xychart-beta
    title "6Morpheus6/Agent_Smith-Reloaded 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-26 20 → 2026-12-25 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ad2b37213603` · [字段定义](../../DATASET.md)*
