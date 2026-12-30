# anak1n-twelf/rune-signal

⭐ 17 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/anak1n-twelf/rune-signal) · 个人维护 · 中文 README

**OpenCode Rune 插件：会话活动与用量一览及动态点阵背景**

面向 OpenCode Rune 的 GUI 插件，在 Home 与 New session 两个屏幕插槽渲染信息块与动态点阵字段：展示当日 tokens/会话数/花费、14 天活动条、连续天数、22 种可自选小组件与多种主题。数据仅读取所在 OpenCode 服务器已有的会话与模型信息（合同 1.22），不新增存储、不经自有服务器。安装依赖 OpenCode Rune 1.22+，仅支持 Windows 与 Linux，无构建步骤，可选 zip 手动安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个屏幕插槽（home.main / new-session.composer.after），不新增标签页
- 22 种小组件与 6 个插槽，含 tokens、花费、时段节奏、Go 限额等
- 十余种动画背景字段，会话运行时加快、支持 reduced-motion 冻结
- 仅读取 OpenCode 服务器已有数据，无自有服务器与新存储

## 适用场景

- 在 OpenCode Home 屏一眼查看当日 token 用量与花费
- 为新建会话界面添加随会话活动变化的动态背景
- 追踪 14 天使用节奏与连续使用天数

## 场景标签

 · 领域:开发工具/IDE插件

## 证据(README 行号)

> L16: Signal is a quiet layer over the two screens you open most. It reads the sessions and models the app already
> L22: - **No new stored data.** Counts and costs come from the sessions and models the app already has, and the Go limits
> L97: Requires **OpenCode Rune 1.22 or newer** (contract `1.22`) on **Windows or Linux**. With `#main`, OpenCode Desktop

## 星数曲线

```mermaid
xychart-beta
    title "anak1n-twelf/rune-signal 星数(近 10 点)"
    x-axis ["2026-12-06", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30"]
    y-axis "stars" 7 --> 18
    line [8, 9, 10, 12, 11, 13, 14, 16, 17, 17]
```

2026-12-06 8 → 2026-12-30 17（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f362f598e95c` · [字段定义](../../DATASET.md)*
