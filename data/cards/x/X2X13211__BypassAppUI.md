# X2X13211/BypassAppUI

⭐ 41 · C# · 推送 2026-12-30 · [GitHub](https://github.com/X2X13211/BypassAppUI) · 个人维护

**为 Zapret 与 Antigravity Bypass 提供统一更新与图形界面的 Windows 工具**

用 C# / .NET MAUI 编写的 Windows 桌面应用，核心任务是合并并自动化 Zapret 与 Antigravity Bypass 两套绕行工具的更新与运行：自动从 GitHub Releases 下载并准备二进制文件、自动定位已安装的 Antigravity 目录、提供 YouTube/Discord 分离开关、按响应时间自动挑选最快 Zapret 策略或手动选择 .bat 配置，并提供诊断报告、系统托盘、双主题与日志。运行需管理员权限（WinDivert 驱动），杀软可能报 PUA 需自行配置例外。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键启停两种绕行模式，自动从 GitHub 下载并更新二进制与策略列表
- Zapret「自动」模式测试各策略响应时间并启动最快者
- 应用自身、Zapret 与 Antigravity Bypass 三方均支持自动更新
- 内置诊断报告、状态监控面板与独立日志

## 适用场景

- 在 Windows 上统一管理和更新 Zapret 的下载、策略与启停
- 为 Antigravity 保持绕行连接并监控其服务与 CLI 状态
- 为 YouTube / Discord 分别配置与测试绕行策略

## 场景标签

 · 领域:网络工具/桌面应用

## 证据(README 行号)

> L37: ### 1. Antigravity Bypass
> L47: ### 2. Zapret (YouTube / Discord)

## 星数曲线

```mermaid
xychart-beta
    title "X2X13211/BypassAppUI 星数(近 9 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 34 --> 47
    line [35, 41, 42, 45, 46, 43, 42, 41, 41]
```

2026-12-21 35 → 2027-01-02 41（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `079188a65a0f` · [字段定义](../../DATASET.md)*
