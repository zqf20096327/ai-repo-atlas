# Nanako0129/Syrtis-Windows

⭐ 47 · C# · MIT · 推送 2026-12-01 · [GitHub](https://github.com/Nanako0129/Syrtis-Windows) · 个人维护 · 中文 README

**给 AI 编码助手用户监控 token 用量、费用与订阅额度的托盘工具**

TokenBar 的 Windows 移植版，采用相同的 Rust 解析核心（tokscale-core，Git 子模块）加 WinUI 3 原生外壳。托盘常驻，读取七个 agent CLI 已写入本地的登录凭据来展示配额，不做代理请求；凭据只发送到对应厂商端点。提供八种视图（总览/额度/模型/月/日/小时/统计/Agents）、七种托盘图标显示模式、D3D11 渲染的 3D 贡献图、Velopack 驱动的应用内更新，界面支持繁体中文与英文。安装走四个发布渠道（x64/arm64 的 Full/Lite，Lite 版安装时获取 .NET 10），另支持 Scoop；也给出从源码构建的完整流程（Rust 1.96.1 + .NET SDK 10.0.301）。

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

- 读取七个 agent CLI 的本地凭据展示配额，含 WSL 内 Claude Code 转录目录扫描支持
- 托盘图标七种显示模式（今日/累计 token、费用、token/分钟、剩余额度）
- 额度视图含热力图、按客户端窗口归属与用量归因子系统
- Full 渠道捆绑 .NET 运行时；Scoop 官方 bucket 安装与更新

## 适用场景

- 使用多个 AI 编码 CLI 时在托盘统一查看 token 用量与花费
- 监控各厂商订阅额度窗口与剩余配额
- WSL 里跑 Claude Code 但 Windows 端显示 0 token 时配置跨目录扫描

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: Windows port of TokenBar — the
> L72: The app reads quota for seven agent CLIs, using credentials already written to disk by a login
> L122: |Rust core|`crates/tb_core_ffi` + `vendor/tokscale-core`|Public shared engine pinned as a Git submodule; consumer 

## 星数曲线

```mermaid
xychart-beta
    title "Nanako0129/Syrtis-Windows 星数(近 8 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04"]
    y-axis "stars" 39 --> 48
    line [42, 40, 42, 43, 44, 46, 47, 47]
```

2026-11-01 42 → 2026-12-04 47（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `2f03d4d16d80` · [字段定义](../../DATASET.md)*
