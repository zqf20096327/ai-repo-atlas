# xal-sh/xal

⭐ 37 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/xal-sh/xal) · [官网](https://xal.sh) · 个人维护

**面向开发者的插件化终端编程 agent 工具**

一个终端编码 harness，核心为 headless agent，所有能力以插件形式提供。基于 OpenTUI 构建，提供 plan/normal/yolo 三种模式的 TUI，支持配置文件默认模式与命令行覆盖。通过 POSIX shell 脚本在 macOS/Linux/Windows（x64/arm64，glibc/musl）安装 beta 版，内置 xal update 自更新，并附带离线帮助加载与插件创建辅助命令。目前仅有 beta 渠道，可能存在破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- headless agent 核心，能力全部以插件形式组织
- 支持 plan/normal/yolo 三种 TUI 模式及配置化默认值
- macOS/Linux/Windows x64/arm64（glibc/musl）一键安装与自更新
- 内置 xal-help 离线加载文档、xal-plugin 创建与激活插件

## 适用场景

- 在终端内以 agent 辅助完成编码任务
- 通过插件扩展定制自己的编码工作流
- 使用 plan 模式让 agent 先规划再执行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: A terminal coding harness with a headless agent core where every capability, is a plugin
> L46: The documentation covers configuration, the TUI, permissions, providers, integrations, plugins, reusable instructio

## 星数曲线

```mermaid
xychart-beta
    title "xal-sh/xal 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-12-11"]
    y-axis "stars" 36 --> 39
    line [38, 37, 37]
```

2026-11-12 38 → 2026-12-11 37（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `58219420fa18` · [字段定义](../../DATASET.md)*
