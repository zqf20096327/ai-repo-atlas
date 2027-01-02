# AhmedAlDiab/MindPalace-The-Open-Game-Engine

⭐ 11 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/AhmedAlDiab/MindPalace-The-Open-Game-Engine) · [官网](https://mindpalaceengine.com) · 个人维护

**面向 coding agent 的确定性 Rust 2D/3D 游戏引擎**

MindPalace 是用 Rust 编写的开源游戏引擎，目标平台为 Android（arm64-v8a）与 Web，核心机制是让 agent 通过 `mp` CLI 完成编辑 JSON 场景、validate、replay、按 state hash 断言的闭环工作流，输出结构化退出码 0–5 与修复提示；工程上强制基础 APK 小于 5MB 与 16KB 页对齐。核心流程离线可用，无视觉编辑器，无内置联网多人，2D 物理与 3D 渲染能力有明确边界声明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 确定性模拟：固定 seed/输入/日期可复现 state hash，退出码 0–5
- 编辑-验证-重放-断言的 CLI 工作流，供 coding agent 调用
- Android 基础 APK 小于 5,000,000 B 与 16KB 页对齐硬约束
- 支持 2D、混合 3D、Android、Web（WebGPU/WebGL2）多目标构建

## 适用场景

- 让 coding agent 通过 JSON 报告与退出码自动验证游戏改动
- 在严格包体预算下开发并发布 Android 休闲游戏
- 用 JSON 场景加 Rust 或 Luau 脚本构建 2D 或混合 3D 游戏
- 生成 Web 离线 bundle 在 HTTP 托管环境运行

## 场景标签

 · 领域:游戏开发/引擎

## 证据(README 行号)

> L1: # The game engine your agent can verify
> L3: **MindPalace** is an open-source Rust engine for 2D and hybrid 3D Android games,
> L15: editor. Edit JSON scenes, Rust, or Luau, then use the same `mp` commands, JSON

## 星数曲线

```mermaid
xychart-beta
    title "AhmedAlDiab/MindPalace-The-Open-Game-Engine 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 5 --> 12
    line [6, 7, 11, 11]
```

2026-12-27 6 → 2027-01-02 11（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `32877e3edac3` · [字段定义](../../DATASET.md)*
