# imsai-sh/fish-pocket

⭐ 561 · Swift · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/imsai-sh/fish-pocket) · [官网](https://apps.apple.com/cn/app/fish-pocket/id6830703602) · 个人维护 · 中文 README

**在 iPhone/iPad 本机运行 DeepSeek Harness 智能体引擎的原生 App**

开源 iOS 应用，把 DSH（DeepSeek Harness）Agent 引擎嵌入 App 本机运行，界面用 SwiftUI 重写，不依赖电脑或服务器。功能对齐 DSH 官方 Web UI（对话、工具调用、审批、插件、子智能体等），并增加本机能力（日历/提醒/健康等）、操控其他 App（iCTRL）、生成 Mini Apps 小工具、常驻 Bot 团队、远程管理电脑上的 Codex/Claude Code/DSH 会话。通过原生嵌入 Node 24、Python 3.15、libgit2、FFmpeg 绕过 iOS 子进程限制。需 iOS 17+，模型调用需联网，默认用 DeepSeek 账号或 API Key。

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

- DSH Agent 引擎经 nodejs-mobile/Python iOS 构建/libgit2/FFmpeg 原生嵌入 App 本机运行
- 智能体可调用系统日历、提醒、健康、照片、地图等 iOS 本机能力，并可经 iCTRL 操控其他 App
- 远程登录后可在手机上管理电脑与服务器中的 Codex、Claude Code、DSH 会话
- 对 DSH 社区下载量前 50 插件抽样测试：42 个直接可用，2 个暂不可用

## 适用场景

- 在手机上不开电脑直接运行智能体完成编码和日常任务
- 让智能体把日程写进系统日历、替我在其他 App 里点按操作
- 通勤时在 Apple Watch 上审批智能体的执行请求
- 远程查看并接管家里电脑上跑的 Claude Code 会话

## 场景标签

`编码 Agent` `AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  在 iPhone 和 iPad 上本机运行 DSH（DeepSeek Harness），界面完全原生
> L185: Fish Pocket 是一款开源的 iOS App，把 DeepSeek Harness（简称 DSH）的整个 Agent 引擎装进 iPhone 和 iPad，在本机运行。不用连电脑，也不用连服务器，界面用 SwiftUI 
> L60: - **功能对齐官方 Web UI：** 对话、工具调用、文件编辑、搜索、计划模式、审批、子智能体、智能体团队协作、定时任务和插件，DSH 官方 Web UI 能做的这里都能做。新会话选「创造模式」，还能让智能体替你写插件。

## 星数曲线

```mermaid
xychart-beta
    title "imsai-sh/fish-pocket 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 262 --> 581
    line [288, 321, 365, 382, 402, 413, 421, 434, 445, 448, 458, 469, 476, 488, 499, 508, 516, 522, 527, 530, 536, 541, 544, 545, 549, 555]
```

2026-11-17 288 → 2026-12-16 555（+267）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `2798377818fd` · [字段定义](../../DATASET.md)*
