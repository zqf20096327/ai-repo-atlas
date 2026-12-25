# Miruku-H/Shima

⭐ 55 · C# · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Miruku-H/Shima) · [官网](https://shima.miruku.tech) · 个人维护 · 中文 README

**给 Windows 用户的灵动岛桌面组件：显示额度、AirPods 电量与歌词**

基于 fttawa/IslandX（MIT）演进的 Windows 桌面灵动岛组件，常驻屏幕顶部，覆盖音乐控制与多源逐字歌词（AMLL TTML DB/网易云/LRCLIB）、AirPods 原生 BLE 电量卡片、Antigravity (agy) 5h/7d 额度与上下文只读解析、剪贴板历史与文件中转站等。空闲自动停渲，宣称约 0% 空闲 CPU；歌词、天气等联网功能默认关闭。提供安装版与免安装单文件两种形态，源码编译需 .NET 10 SDK。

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

- Antigravity 双池额度监控与本地只读上下文窗口拆解
- 多源逐字歌词引擎（AMLL/网易云 YRC/LRCLIB）与耳机延迟自校准
- AirPods 原生 BLE 三栏电量、开盖弹窗与摘下自动暂停
- Windows x64/ARM64 双架构，安装版与免安装单文件

## 适用场景

- 在使用 Antigravity 编码时随时查看额度与上下文余量
- 桌面顶部显示逐句歌词并控制音乐播放
- 在 Windows 上查看 AirPods 左右耳与充电盒电量
- 用剪贴板历史与临时文件中转站辅助日常操作

## 场景标签

 · 领域:桌面工具/系统美化

## 证据(README 行号)

> L24: Shima 常驻屏幕顶部中央，还原 iOS 原生灵动岛流体质感（iOS-style fluid Dynamic Island），平时是一颗安静的胶囊；音乐响起、AirPods 开盖、文件拖近或运行 Antigravity（`agy
> L45: - **Antigravity (AGY) 额度与上下文监控** — 同步展示 5 小时与 7 天双池额度及见底预估，支持多账号自定义短别名；内置零插件原生上下文窗口拆解（8 类 Token 占比、触顶 ETA 与外置预警微胶囊）
> L152: 前往 Releases 或 官方网站 下载 **Windows 安装版（`Shima-Setup.exe`）** 或 **免安装单文件版（`Shima.exe`）**——两种版本共用本地设置，无需安装 .NET 运行时（Wind

## 星数曲线

```mermaid
xychart-beta
    title "Miruku-H/Shima 星数(近 10 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 59
    line [6, 7, 9, 12, 13, 31, 46, 47, 48, 55]
```

2026-12-09 6 → 2026-12-25 55（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ba4bbec501c0` · [字段定义](../../DATASET.md)*
