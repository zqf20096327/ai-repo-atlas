# PythonnotJava/RemindAI

⭐ 205 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/PythonnotJava/RemindAI) · [官网](https://www.robot-shadow.cn/extend/remindai/) · 个人维护 · 中文 README

**基于 Rust+Tauri2 的桌面 AI Agent 助手，带长期记忆与 Live2D 形象**

RemindAI 是一款 Windows 桌面 AI Agent 应用，V2 版使用 Rust 与 Tauri 2.0 重写，README 标称启动内存占用 8.7MB。功能包括根据上下文生成流程图的 archify 命令、用于 token 节省的 rtk 命令、基于 qdrant 的长期记忆快速索引、ripgrep 增强匹配，以及 Live2D 像素精灵演示形象。完整依赖需查阅 dependencies.txt；目前仅提供 Windows 测试版编译产物，其他系统需自行编译测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Rust+Tauri 2.0 桌面实现，README 标称启动内存占用 8.7MB
- 基于 qdrant 的长期记忆快速索引
- 内置 archify 流程图生成命令与 rtk token 节省命令
- 提供 Windows 便携版下载，含 Live2D 演示形象

## 适用场景

- 在 Windows 桌面运行带长期记忆的 AI Agent
- 对上下文内容自动生成流程图
- 需要 token 节省与本地记忆索引的 Agent 使用场景

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L19: RemindAI V2采用rust+Tauri2.0实现，兼具性能和速度（**启动内存占用仅仅8.7MB**）。
> L32: - qdrant：配合长期记忆进行快速索引

## 星数曲线

```mermaid
xychart-beta
    title "PythonnotJava/RemindAI 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-21", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 200 --> 206
    line [201, 202, 203, 204, 205, 205]
```

2026-12-02 201 → 2026-12-31 205（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `5ac537fae6a1` · [字段定义](../../DATASET.md)*
