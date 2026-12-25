# Miruku-H/Shima

⭐ 55 · C# · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Miruku-H/Shima) · [官网](https://shima.miruku.tech) · 个人维护 · 中文 README

**开源 Windows 灵动岛：Antigravity 额度监控与 AirPods/歌词悬浮胶囊**

以 .NET/WPF 实现的 Windows 桌面顶部常驻胶囊，运行 Antigravity (agy) AI Agent 时自动展开。核心功能包括 AGY 5h/7d 双池额度与上下文窗口只读解析（读取 ~/.gemini/antigravity 本地数据库，不联网）、Codex/ChatGPT 限额读取（每 5 分钟）、AirPods 原生 BLE 三栏电量、AMLL/网易云/LRCLIB 多源逐字歌词与延迟自校准、DPAPI 加密剪贴板历史与文件中转站。提供安装版与免安装版，空闲自动停渲，联网功能默认关闭，MIT 许可，支持 x64/ARM64。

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

- Antigravity (AGY) 额度与上下文窗口本地只读监控，支持多账号别名
- AirPods 原生 BLE 开盖弹窗与三栏电量，摘下自动暂停
- AMLL TTML DB / 网易云 yrc / LRCLIB 多源逐字歌词与 WASAPI 延迟自校准
- DPAPI 加密剪贴板历史与临时文件中转站，零遥测、联网默认关闭

## 适用场景

- 使用 Antigravity (agy) AI Agent 时在桌面实时查看额度与上下文用量
- 连接 AirPods 后查看电量并在摘戴时自动控制播放
- 桌面常驻显示逐字歌词并微调蓝牙耳机歌词延迟
- 本地管理剪贴板历史与拖拽暂存文件

## 场景标签

 · 领域:桌面工具/系统组件

## 证据(README 行号)

> L24: Shima 常驻屏幕顶部中央，还原 iOS 原生灵动岛流体质感（iOS-style fluid Dynamic Island），平时是一颗安静的胶囊；音乐响起、AirPods 开盖、文件拖近或运行 Antigravity（`agy
> L45: - **Antigravity (AGY) 额度与上下文监控** — 同步展示 5 小时与 7 天双池额度及见底预估，支持多账号自定义短别名；内置零插件原生上下文窗口拆解（8 类 Token 占比、触顶 ETA 与外置预警微胶囊）
> L180: - **Antigravity 额度自动读取** — 检测到 `~/.gemini/antigravity` 目录时自动启用 AGY 模块，以只读方式读取其本地数据库（`conversations/*.db`）与外部同步数据（优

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b0b3ca294823` · [字段定义](../../DATASET.md)*
