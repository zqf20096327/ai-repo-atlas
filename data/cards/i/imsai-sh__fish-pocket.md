# imsai-sh/fish-pocket

⭐ 527 · Swift · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/imsai-sh/fish-pocket) · [官网](https://apps.apple.com/cn/app/fish-pocket/id6830703602) · 个人维护 · 中文 README

**在 iPhone/iPad 本机运行 DeepSeek Harness 智能体引擎的原生 App**

开源 iOS App，把 DSH（DeepSeek Harness）的 Agent 引擎以 nodejs-mobile 等方式嵌入 App 内本机运行，无需电脑或服务器，界面用 SwiftUI 原生重写。功能对齐 DSH 官方 Web UI（对话、工具调用、审批、子智能体、插件等），并增加 iOS 本机能力（日历/健康/照片）、经 iCTRL 操控其他 App、生成可放到主屏幕的 Mini Apps、常驻 Bot 团队，以及远程管理电脑上 Codex/Claude Code/DSH 会话。模型调用需联网，用 DeepSeek 账号或 API Key，App 内购额度为可选渠道。App 免费、MIT 开源，商用需先取得授权。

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

- DSH 引擎嵌入 App 本机运行，会话留在设备上
- 内置 Node/Python 3.15/Git(libgit2)/FFmpeg 原生运行时
- 智能体可调用 iOS 本机能力并经 iCTRL 操控其他 App
- 远程管理电脑与服务器上的 Codex/Claude Code/DSH 会话

## 适用场景

- 在手机上离机运行智能体编码与工具调用任务
- 让智能体代为操作日历、提醒、设置等其他 App
- 生成可放到主屏幕的自用小工具和小游戏
- 在手机上跟进电脑端 Codex/Claude Code 会话进度并响应审批

## 场景标签

`编码 Agent` `AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  在 iPhone 和 iPad 上本机运行 DSH（DeepSeek Harness），界面完全原生
> L60: - **功能对齐官方 Web UI：** 对话、工具调用、文件编辑、搜索、计划模式、审批、子智能体、智能体团队协作、定时任务和插件，DSH 官方 Web UI 能做的这里都能做。新会话选「创造模式」，还能让智能体替你写插件。
> L73: 模型调用仍然需要联网，用 DeepSeek 账号或 API Key 都可以。都没有的话，可以登录 Fish Pocket 账号，用 App 内购买的额度对话，按用量扣积分，买了不会过期（仅 App Store 和 TestFlig

## 星数曲线

```mermaid
xychart-beta
    title "imsai-sh/fish-pocket 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 111 --> 564
    line [148, 185, 205, 226, 245, 262, 274, 288, 321, 365, 382, 402, 413, 421, 434, 445, 448, 458, 469, 476, 488, 499, 508, 516, 522, 527]
```

2026-11-08 148 → 2026-12-07 527（+379）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `85800879b1b6` · [字段定义](../../DATASET.md)*
