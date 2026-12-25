# imsai-sh/fish-pocket

⭐ 591 · Swift · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/imsai-sh/fish-pocket) · [官网](https://apps.apple.com/cn/app/fish-pocket/id6830703602) · 个人维护 · 中文 README

**在 iPhone/iPad 本机运行 DeepSeek Harness 的开源 iOS 客户端**

把 DSH（DeepSeek Harness）Agent 引擎以原生方式嵌入 iOS App：因 iOS 禁止子进程，通过 nodejs-mobile、官方 iOS 版 Python 3.15、静态链接 libgit2 与源码编译的 FFmpeg 以线程形式提供运行时，引擎文件未改动。界面全部用 SwiftUI 重写，功能对齐 DSH 官方 Web UI（对话、工具调用、审批、插件、子智能体等），并提供本机能力调用、iCTRL 操控手机、Mini Apps、Bot 模式与远程管理电脑上 Codex/Claude Code/DSH 会话。App Store/TestFlight 分发，也可按 README 自行编译；模型调用需联网并用 DeepSeek 账号或 API Key。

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

- Node 24、Python 3.15、libgit2、FFmpeg 以原生代码嵌入 App，引擎跑在手机本机
- 智能体可调用日历、提醒、健康、照片等 iOS 本机能力，并经 iCTRL 操控其他 App
- 对话式生成 Mini Apps，可添加到主屏幕与小组件
- 远程管理电脑/服务器上的 Codex、Claude Code 与 DSH 会话

## 适用场景

- 出门在外用手机跑代码 Agent 会话并回应审批
- 让智能体直接读写日历、提醒事项和健康数据
- 在手表上查看任务进度并批准危险操作
- 远程盯守家里电脑上跑着的 Codex/Claude Code 会话

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5:  在 iPhone 和 iPad 上本机运行 DSH（DeepSeek Harness），界面完全原生
> L60: - **功能对齐官方 Web UI：** 对话、工具调用、文件编辑、搜索、计划模式、审批、子智能体、智能体团队协作、定时任务和插件，DSH 官方 Web UI 能做的这里都能做。新会话选「创造模式」，还能让智能体替你写插件。
> L186: Fish Pocket 是一款开源的 iOS App，把 DeepSeek Harness（简称 DSH）的整个 Agent 引擎装进 iPhone 和 iPad，在本机运行。不用连电脑，也不用连服务器，界面用 SwiftUI 

## 星数曲线

```mermaid
xychart-beta
    title "imsai-sh/fish-pocket 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 431 --> 605
    line [445, 448, 458, 469, 476, 488, 499, 508, 516, 522, 527, 530, 536, 541, 544, 545, 549, 555, 561, 566, 570, 573, 574, 576, 578, 583, 591]
```

2026-11-26 445 → 2026-12-25 591（+146）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `f4faef14aecf` · [字段定义](../../DATASET.md)*
