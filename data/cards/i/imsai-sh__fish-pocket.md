# imsai-sh/fish-pocket

⭐ 516 · Swift · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/imsai-sh/fish-pocket) · [官网](https://apps.apple.com/cn/app/fish-pocket/id6830703602) · 个人维护 · 中文 README

**在 iPhone/iPad 本机运行 DeepSeek Harness 智能体引擎的 iOS App**

开源 iOS 应用，把 DSH（DeepSeek Harness）Agent 引擎整体嵌入 App 内运行，无需电脑或服务器，界面用 SwiftUI 原生重写。引擎通过 nodejs-mobile、官方 iOS 版 Python、libgit2、源码编译的 FFmpeg 以原生代码方式嵌入（因 iOS 不允许子进程，运行时以线程形式工作）。功能对齐 DSH 官方 Web UI，另提供本机能力（日历/健康/照片等）、操控其他手机 App（依赖第三方开源 iCTRL）、生成 Mini Apps 小工具、常驻 Bot 团队与远程管理电脑上的 Codex/Claude Code 会话。模型调用需联网，默认用 DeepSeek 账号或 API Key，也可配置其他服务商；App Store/TestFlight 版提供可选的按量计费账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DSH Agent 引擎在 iOS 本机运行，Node 24/Python 3.15/libgit2/FFmpeg 以原生代码嵌入
- 智能体可直接调用 iOS 本机能力（日历、提醒事项、健康、照片、地图等）并操控其他 App
- 对话内生成 Mini Apps 小工具，可添加到主屏幕
- Apple Watch 审批、灵动岛/锁屏小组件、iPad 多窗口与 iPhone Duo 适配

## 适用场景

- 手机上本地运行编码/日常智能体会话，不开电脑
- 让智能体读写日历、提醒、健康数据并代办手机操作
- 在手机上远程跟进电脑与服务器里的 Codex/Claude Code/DSH 会话

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L7:  本机运行不靠电脑，不靠服务器，不是网页套壳。引擎就跑在 App 里，每个页面都用 SwiftUI 重写，iPhone 和 iPad 都是原生体验。
> L185: Fish Pocket 是一款开源的 iOS App，把 DeepSeek Harness（简称 DSH）的整个 Agent 引擎装进 iPhone 和 iPad，在本机运行。不用连电脑，也不用连服务器，界面用 SwiftUI 

## 星数曲线

```mermaid
xychart-beta
    title "imsai-sh/fish-pocket 星数(近 24 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 112 --> 552
    line [148, 185, 205, 226, 245, 262, 274, 288, 321, 365, 382, 402, 413, 421, 434, 445, 448, 458, 469, 476, 488, 499, 508, 516]
```

2026-11-08 148 → 2026-12-05 516（+368）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `31d4d641573b` · [字段定义](../../DATASET.md)*
