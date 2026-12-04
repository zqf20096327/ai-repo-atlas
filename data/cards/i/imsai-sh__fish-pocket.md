# imsai-sh/fish-pocket

⭐ 508 · Swift · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/imsai-sh/fish-pocket) · [官网](https://apps.apple.com/cn/app/fish-pocket/id6830703602) · 个人维护 · 中文 README

**在 iPhone/iPad 本机运行 DeepSeek Harness 智能体引擎的原生 App**

开源 iOS 应用，把 DeepSeek Harness（DSH）Agent 引擎嵌入 App 内在本机运行，无需电脑或服务器；界面用 SwiftUI 重写，功能对齐 DSH 官方 Web UI。智能体可调用 iOS 系统能力（日历、提醒、健康、照片、地图），配合开源 iCTRL 操控其他 App，可生成放入主屏幕的 Mini Apps，提供常驻 Bot 模式与远程管理电脑上 Codex/Claude Code/DSH 会话。模型调用需联网，用 DeepSeek 账号或 API Key。App 免费，MIT 开源，商用需取得授权。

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

- DSH Agent 引擎嵌入 App 本机运行，Node/Python/libgit2/FFmpeg 以原生代码内置
- 智能体可调用日历、提醒、健康、照片等 iOS 本机能力，并可经 iCTRL 操控其他 App
- 对话生成的 Mini Apps 可加入主屏幕；支持 Bot 模式、灵动岛、Siri、iPad 多窗口
- 远程管理电脑/服务器上的 Codex、Claude Code 和 DSH 会话

## 适用场景

- 在手机上直接跑编程智能体，不用开电脑
- 让智能体读日历建提醒、替我操作其他 App
- 在手机上跟进电脑上 Codex/Claude Code 会话的进度和审批

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5:  在 iPhone 和 iPad 上本机运行 DSH（DeepSeek Harness），界面完全原生
> L185: Fish Pocket 是一款开源的 iOS App，把 DeepSeek Harness（简称 DSH）的整个 Agent 引擎装进 iPhone 和 iPad，在本机运行。不用连电脑，也不用连服务器，界面用 SwiftUI 
> L193: 不用。远程客户端需要一台一直开着联网的电脑，Fish Pocket 的引擎就在 App 里，有手机就能用。只有调用模型时需要联网。

## 星数曲线

```mermaid
xychart-beta
    title "imsai-sh/fish-pocket 星数(近 23 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 112 --> 544
    line [148, 185, 205, 226, 245, 262, 274, 288, 321, 365, 382, 402, 413, 421, 434, 445, 448, 458, 469, 476, 488, 499, 508]
```

2026-11-08 148 → 2026-12-04 508（+360）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `db811f19ae77` · [字段定义](../../DATASET.md)*
