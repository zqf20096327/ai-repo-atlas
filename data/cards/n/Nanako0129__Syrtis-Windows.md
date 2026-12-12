# Nanako0129/Syrtis-Windows

⭐ 47 · C# · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Nanako0129/Syrtis-Windows) · 个人维护

**Windows 托盘工具：监控 AI 编程 CLI 的 token 用量与配额**

macOS 工具 TokenBar 的 Windows 移植版，共用 Rust 解析核心（tokscale-core），外壳为 WinUI 3。读取七个 agent CLI（Claude Code、Codex、GitHub Copilot、Grok 等）写入本地的登录凭据与用量记录，在托盘浮层中展示概览、配额热图、按模型/日/小时统计与用量归属，托盘图标支持七种显示模式；提供 D3D11 渲染的 3D 贡献图、Velopack 应用内更新与繁体中文界面。安装走安装包或 Scoop，不含源码编译要求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取七个 agent CLI 的本地凭据，解析 token 用量、成本与订阅配额
- 配额视图含热图、按客户端窗口与用量归属子系统
- 托盘图标七种显示模式与 D3D11 3D 贡献图
- Velopack 应用内更新；x64/arm64 四个安装通道（Full 捆绑 .NET 10，Lite 安装时获取）

## 适用场景

- 在 Windows 上监控 Claude Code/Codex 等 CLI 的当日 token 消耗与费用
- 查看订阅配额剩余并用热图追踪用量窗口
- 通过 WSL 读取 Linux 侧 Claude Code 的记录

## 场景标签

 · 领域:开发者工具/桌面监控

## 证据(README 行号)

> L3: Windows port of TokenBar — the
> L72: The app reads quota for seven agent CLIs, using credentials already written to disk by a login
> L25: - **Tray icon**, seven display modes (today/total tokens, today/total cost, tokens-per-minute,

## 星数曲线

```mermaid
xychart-beta
    title "Nanako0129/Syrtis-Windows 星数(近 6 点)"
    x-axis ["2026-11-13", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-12"]
    y-axis "stars" 41 --> 48
    line [42, 43, 44, 46, 47, 47]
```

2026-11-13 42 → 2026-12-12 47（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `59a2147ce614` · [字段定义](../../DATASET.md)*
