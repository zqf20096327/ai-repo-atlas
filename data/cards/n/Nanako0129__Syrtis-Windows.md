# Nanako0129/Syrtis-Windows

⭐ 47 · C# · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Nanako0129/Syrtis-Windows) · 个人维护 · 中文 README

**AI 编码代理 token 用量与配额的 Windows 托盘监控器**

TokenBar 的 Windows 移植版，保留同一 Rust 解析核心，外壳为 WinUI 3。应用常驻系统托盘，读取七个 AI 编码代理 CLI 已写入本机的登录凭据，解析 token 用量、费用与订阅配额，提供 Overview/Quota/Models 等 8 个面板、7 种托盘图标显示模式、D3D11 渲染的 3D 贡献图，基于 Velopack 的应用内更新，界面支持英语与繁体中文。安装提供 x64/arm64 四个通道（Full 内置 .NET，Lite 安装时获取）；WSL 内运行 Claude Code 时需配置 TOKSCALE_EXTRA_DIRS 指向 Linux 侧转录目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取七个代理 CLI 的本地凭据，解析 token 用量、费用与订阅配额
- Quota 面板含热力图、每客户端窗口与用量归属子系统
- 7 种托盘图标模式与 D3D11 实时 3D 贡献图
- Scoop 安装与 Velopack 应用内更新，繁体中英双语界面

## 适用场景

- 同时使用多个 AI 编码代理 CLI 时集中查看 token 消耗
- 跟踪订阅配额余量与用量窗口
- 统计各模型的月度/日/小时用量明细

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: Windows port of TokenBar — the
> L19: - **Eight lenses** in the flyout: Overview, Quota, Models, Monthly, Daily, Hourly, Stats, Agents —
> L72: The app reads quota for seven agent CLIs, using credentials already written to disk by a login

## 星数曲线

```mermaid
xychart-beta
    title "Nanako0129/Syrtis-Windows 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-07"]
    y-axis "stars" 39 --> 48
    line [40, 42, 43, 44, 46, 47, 47]
```

2026-11-07 40 → 2026-12-07 47（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `be754deea3c8` · [字段定义](../../DATASET.md)*
