# Miruku-H/Shima

⭐ 31 · C# · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Miruku-H/Shima) · [官网](https://shima.miruku.tech) · 个人维护 · 中文 README

**开源 Windows 灵动岛：AI Agent 额度监控与 AirPods 电量弹窗**

基于 fttawa/IslandX（MIT）深度演进的 Windows 桌面灵动岛，常驻屏幕顶部中央，以弹簧动效展开卡片。功能包括：Antigravity (agy) AI Agent 的 5 小时/7 天双池额度与上下文窗口本地只读解析、AirPods 原生 BLE 电量卡片与入耳检测自动续播、逐句歌词与天气（默认关闭）、DPAPI 加密剪贴板历史与文件中转站、隐私指示点与多显示器适配。Releases 提供单文件可执行程序，免装 .NET 运行时；源码编译需 .NET 10 SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Antigravity (AGY) 额度与上下文监控：本地只读解析，不联网、不读凭据
- AirPods 原生 BLE 三栏电量、开盖弹窗与摘下暂停/戴回续播
- 剪贴板历史 DPAPI 本地加密与 5 小时自动清空的文件中转站
- 空闲自动停渲（约 0% CPU）、深浅背景自适应、中英双语

## 适用场景

- 在 Windows 上还原 iOS 灵动岛的桌面体验
- 监控 Antigravity AI Agent 的额度用量与上下文占用
- 查看 AirPods 电量并实现入耳自动暂停/续播
- 管理剪贴板历史与临时文件中转

## 场景标签

 · 领域:桌面工具/系统美化

## 证据(README 行号)

> L15: Shima 常驻屏幕顶部中央，还原 iOS 原生灵动岛流体质感（iOS-style fluid Dynamic Island），平时是一颗安静的胶囊；音乐响起、AirPods 开盖、文件拖近或运行 Antigravity（`agy
> L22: - **Antigravity (AGY) 额度与上下文监控** — 同步展示 5 小时与 7 天双池额度及见底预估，支持多账号自定义短别名；内置零插件原生上下文窗口拆解（8 类 Token 占比、触顶 ETA 与高水位提醒）及任
> L69: 前往 Releases 下载单文件程序，双击即可运行，无需安装 .NET 运行时（Windows 10 1809+ / Windows 11 x64）。

## 星数曲线

```mermaid
xychart-beta
    title "Miruku-H/Shima 星数(近 6 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 4 --> 33
    line [6, 7, 9, 12, 13, 31]
```

2026-12-09 6 → 2026-12-21 31（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `28c2c709cd37` · [字段定义](../../DATASET.md)*
