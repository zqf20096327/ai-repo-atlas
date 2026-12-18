# notatestuser/ds4-control

⭐ 729 · Swift · MIT · 推送 2026-12-18 · [GitHub](https://github.com/notatestuser/ds4-control) · [官网](https://github.com/antirez/ds4) · 个人维护

**在 macOS 菜单栏启动、监控本地 DeepSeek V4 服务**

面向 Apple Silicon Mac 用户的菜单栏应用，通过封装 antirez/ds4 的 ds4-server 子进程运行本地 DeepSeek V4/V4.1 模型。功能包括进程启停与健康轮询、V4 Pro/Flash 变体选择（最高 1M 上下文）、内置可断点续传的模型并行下载器、统一内存/GPU/CPU/功耗资源小组件、内嵌聊天，以及一键启动 Pi/Claude Code/BYOC 做本地 agentic 编码。应用自身不含推理，全部推理委托给 ds4-server；启动前按 RAM 做可行性检查，低内存档位依赖 SSD 流式加载且速度受限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 管理 ds4-server 子进程：就绪检测、健康轮询、优雅停止与崩溃检测
- 内置并行模型下载器，支持断点续传与 SHA-256 校验分片装配
- 按 RAM 分级（≥96/256/512 GiB）做启动可行性与上下文预算判定
- 菜单栏直览统一内存、GPU、CPU、功耗指标

## 适用场景

- 在 Apple Silicon Mac 上本地运行 DeepSeek V4 并随时启停
- 为 Claude Code/Pi 等 CLI 配置本地模型做 agentic 编码
- 根据机器内存选择合适的 V4 Pro/Flash 量化变体

## 场景标签

 · 领域:本地 LLM 运行管理工具

## 证据(README 行号)

> L5: A macOS menu bar pane for **DeepSeek V4** and **V4.1** via `dwarfstar`.
> L43: - No embedded inference — all inference is delegated to `ds4-server`.

## 星数曲线

```mermaid
xychart-beta
    title "notatestuser/ds4-control 星数(近 15 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-18"]
    y-axis "stars" 723 --> 798
    line [792, 750, 740, 739, 736, 735, 737, 738, 737, 733, 732, 731, 730, 729, 729]
```

2026-11-19 792 → 2026-12-18 729（-63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d86fda8f2c59` · [字段定义](../../DATASET.md)*
