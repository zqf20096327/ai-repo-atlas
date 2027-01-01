# imsai-sh/fish-pocket

⭐ 618 · Swift · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/imsai-sh/fish-pocket) · [官网](https://apps.apple.com/cn/app/fish-pocket/id6830703602) · 个人维护 · 中文 README

**在 iPhone/iPad 本机运行 DeepSeek Harness 智能体引擎的 iOS App**

开源 iOS App，把 DSH（DeepSeek Harness）Agent 引擎以原生方式嵌入 App，在 iPhone 和 iPad 本机运行，无需连接电脑或服务器，界面用 SwiftUI 重写。功能对齐 DSH 官方 Web UI（对话、工具调用、审批、子智能体、插件等），并增加本机能力桥接（日历/提醒/健康/照片/地图）、通过 iCTRL 操控其他 App、生成可放主屏幕的 Mini Apps、常驻 Bot 团队、经 Agents Anywhere 远程管理电脑上的 Codex/Claude Code/DSH 会话。模型调用需联网，用 DeepSeek 账号或 API Key，默认 DeepSeek 也可配置其他服务商。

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

- Node 24、Python 3.15、libgit2、FFmpeg 以原生框架嵌入 App，引擎文件未改
- 智能体可直接调用 iOS 系统能力：日历、提醒事项、健康、照片、地图等
- 支持灵动岛/锁屏 Live Activity、小组件、Siri/快捷指令、Apple Watch 审批
- 内置浏览器可被智能体直接操作：点按、输入、截图、带登录态请求

## 适用场景

- 在手机上直接跑编码智能体任务，不开电脑
- 让智能体读写系统日历、提醒和健康数据
- 让智能体替我操作其他 App 并回看操作录像
- 在手机上跟进电脑里 Codex、Claude Code 会话的进度和审批

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L186: Fish Pocket 是一款开源的 iOS App，把 DeepSeek Harness（简称 DSH）的整个 Agent 引擎装进 iPhone 和 iPad，在本机运行。不用连电脑，也不用连服务器，界面用 SwiftUI 
> L60: - **功能对齐官方 Web UI：** 对话、工具调用、文件编辑、搜索、计划模式、审批、子智能体、智能体团队协作、定时任务和插件，DSH 官方 Web UI 能做的这里都能做。新会话选「创造模式」，还能让智能体替你写插件。
> L73: 模型调用仍然需要联网，用 DeepSeek 账号或 API Key 都可以。都没有的话，可以登录 Fish Pocket 账号，用 App 内购买的额度对话，按用量扣积分，买了不会过期（仅 App Store 和 TestFlig

## 星数曲线

```mermaid
xychart-beta
    title "imsai-sh/fish-pocket 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 475 --> 631
    line [488, 499, 508, 516, 522, 527, 530, 536, 541, 544, 545, 549, 555, 561, 566, 570, 573, 574, 576, 578, 583, 591, 597, 601, 605, 616, 618]
```

2026-12-02 488 → 2027-01-01 618（+130）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `acb2c61191d3` · [字段定义](../../DATASET.md)*
