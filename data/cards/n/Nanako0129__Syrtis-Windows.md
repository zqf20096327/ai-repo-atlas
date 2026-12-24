# Nanako0129/Syrtis-Windows

⭐ 47 · C# · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Nanako0129/Syrtis-Windows) · [官网](https://github.com/Nanako0129/syrtis) · 个人维护 · 中文 README

**Windows 托盘监控工具：追踪 AI 编码代理的令牌用量与配额**

TokenBar 的 Windows 移植版，以 WinUI 3 为外壳、复用同一 Rust 解析核心（tokscale-core）。读取用户已登录的七个 agent CLI 写入本地的凭据，解析用量与配额并在托盘展示；提供 Overview/Quota/Models 等八个视图、七种托盘图标模式、D3D11 渲染的 3D 活动图、Velopack 应用内更新，界面支持英文与繁体中文。安装通过 releases 页安装包（x64/arm64、Full/Lite 四通道）或 Scoop；与 macOS 版尚有功能差异（如 Discord Rich Presence、多账号 Claude）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取七个 agent CLI 的本地登录凭据以获取用量与配额
- 八个视图与七种托盘图标显示模式
- Quota 视图含用量归属子系统，判定哪个客户端消耗了哪个窗口
- 支持 WSL 内 Claude Code 转录目录的扫描配置

## 适用场景

- 在同一台机器上使用多个 AI 编码 CLI 时统一查看令牌消耗
- 监控各订阅配额的剩余窗口与历史趋势
- WSL 环境下 Claude Code 的用量统计

## 场景标签

 · 领域:开发工具/AI 编码辅助监控

## 证据(README 行号)

> L3: Windows port of TokenBar — the
> L4: menu-bar/tray AI coding-agent token-usage monitor. Same Rust parsing core,
> L72: The app reads quota for seven agent CLIs, using credentials already written to disk by a login

## 星数曲线

```mermaid
xychart-beta
    title "Nanako0129/Syrtis-Windows 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-24"]
    y-axis "stars" 42 --> 48
    line [43, 44, 46, 47, 47]
```

2026-11-25 43 → 2026-12-24 47（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `625f3b552a1d` · [字段定义](../../DATASET.md)*
