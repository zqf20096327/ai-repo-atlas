# Hash-7777/HashNotch

⭐ 11 · Swift · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/Hash-7777/HashNotch) · 个人维护

**MacBook 刘海处显示音乐、系统状态与 AI 用量的面板应用**

运行在 MacBook 刘海下方的 macOS 状态面板，用 Swift 原生编写，提供 17 个可开关的指示器：正在播放（通过系统接口读取任意播放器）、麦克风/摄像头占用徽章、网络速率与分程序用量、电池、功耗、CPU/内存/GPU/温度、磁盘、专注计时器、AI token 用量统计等。无账号、无遥测，唯一的网络请求是获取专辑封面，且可在设置中分别关闭；锁定 Mac 时所有指示器停止。通过 DMG 安装，要求 macOS 12 及以上、Apple Silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 macOS 系统接口读取任意播放器，无需逐应用适配
- 麦克风/摄像头占用徽章与应用图标，只询问系统不录制内容
- AI token 用量统计覆盖 Claude Code 等本机应用（每小时计数）
- 首次启动需确认数据读取清单，拒绝即退出并清除设置

## 适用场景

- 在刘海处一眼查看网速、电池、温度等 Mac 状态
- 查看今天哪些应用占用了麦克风和摄像头
- 统计本机各 AI 工具的每日 token 消耗
- 专注计时与音乐控制不用切换窗口

## 场景标签

 · 领域:桌面工具/系统监控

## 证据(README 行号)

> L9: ### The MacBook notch, made useful. Nothing about you leaves your Mac.
> L66:  AI tokens what you have spent today, across Claude Code, HashCortX, HashCerebrum, Hash LMG and any app that publis

## 星数曲线

```mermaid
xychart-beta
    title "Hash-7777/HashNotch 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-19", "2026-12-22"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-12 10 → 2026-12-22 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `731db41ad938` · [字段定义](../../DATASET.md)*
