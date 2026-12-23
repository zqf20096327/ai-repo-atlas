# Miruku-H/Shima

⭐ 47 · C# · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Miruku-H/Shima) · [官网](https://shima.miruku.tech) · 个人维护 · 中文 README

**Windows 桌面灵动岛：监控 Antigravity 额度、AirPods 电量与歌词**

基于 fttawa/IslandX（MIT）深度演进的 Windows 桌面灵动岛，常驻屏幕顶部以胶囊形态呈现，展开为音乐播放器、歌词、AirPods 电量卡、时钟等卡片。功能包括 Antigravity (agy) 本地只读额度与上下文监控、AMLL/网易云/LRCLIB 多源逐字歌词与延迟校准、AirPods BLE 三栏电量、DPAPI 加密剪贴板历史、文件中转站与省电开关。默认联网功能关闭、零遥测；提供安装版与免安装版，源码编译需 .NET 10 SDK。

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

- Antigravity (agy) 5h/7d 双池额度与上下文窗口本地只读监控
- AMLL TTML DB / 网易云 yrc / LRCLIB 多源逐字歌词与耳机延迟自适应
- AirPods 原生 BLE 开盖弹窗与三栏电量（16 款矢量图标）
- 120fps+ 渲染、空闲自动停渲约 0% CPU，支持 x64 与 ARM64

## 适用场景

- 使用 Antigravity (agy) 时在桌面查看额度与上下文用量
- 佩戴 AirPods 时在桌面查看耳机电量并自动暂停续播
- 听歌时显示逐字双语歌词并校准蓝牙耳机延迟
- 在 Windows 上使用剪贴板历史与临时文件中转站

## 场景标签

 · 领域:桌面工具/系统美化

## 证据(README 行号)

> L24: Shima 常驻屏幕顶部中央，还原 iOS 原生灵动岛流体质感（iOS-style fluid Dynamic Island），平时是一颗安静的胶囊；音乐响起、AirPods 开盖、文件拖近或运行 Antigravity（`agy
> L39: - **Antigravity (AGY) 额度与上下文监控** — 同步展示 5 小时与 7 天双池额度及见底预估，支持多账号自定义短别名；内置零插件原生上下文窗口拆解（8 类 Token 占比、触顶 ETA 与外置预警微胶囊）
> L146: 前往 Releases 或 官方网站 下载 **Windows 安装版（`Shima-Setup.exe`）** 或 **免安装单文件版（`Shima.exe`）**——两种版本共用本地设置，无需安装 .NET 运行时（Wind

## 星数曲线

```mermaid
xychart-beta
    title "Miruku-H/Shima 星数(近 8 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2 --> 51
    line [6, 7, 9, 12, 13, 31, 46, 47]
```

2026-12-09 6 → 2026-12-23 47（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f6ed95ee7802` · [字段定义](../../DATASET.md)*
