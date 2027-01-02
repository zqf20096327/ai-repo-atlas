# jacklandrin/OnlySwitch

⭐ 6,136 · Swift · MIT · 推送 2026-12-31 · [GitHub](https://github.com/jacklandrin/OnlySwitch) · [官网](https://onlyswitch.click/) · 个人维护 · 中文 README

**macOS 菜单栏一体化工具：聚合系统开关并内置 AI 助手**

将隐藏桌面图标、暗色模式、保持唤醒、刘海管理等日常 macOS 控件集中到一个可自定义的菜单栏应用，支持增删排序开关、绑定快捷键、放置桌面小组件，并提供定时任务、每应用音量混音器、系统监控、浏览器书签、远程控制（iOS 端 OnlyRemote）等功能。AI 部分包括：语音/文本询问屏幕内容的 Skywalk（需 macOS 26+）、可跨应用执行任务的 Agent、AI 生成皮肤的桌面宠物，以及 Codex/Claude 用量监控标签。通过 Homebrew 或 DMG 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30+ 内置开关（暗色模式、Keep Awake、静音麦克风、番茄钟等）支持搜索与排序
- Skywalk 屏幕问答与跨应用操作，逐步确认并识别密码/支付等风险后停止
- 语音在本地识别，录音不保存不上传；屏幕截图不保存
- 每应用音量、10 段均衡器与多输出路由（macOS 14.4+）

## 适用场景

- 把常用的 macOS 系统开关集中到一个菜单栏面板管理
- 用语音或文本询问屏幕内容并让 AI 代为操作应用
- 从 iPhone/iPad 远程控制 Mac 的开关与媒体播放
- 定时自动化重复的 Mac 操作（如定时清空废纸篓）

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L13: OnlySwitch puts everyday macOS controls—such as hiding desktop icons, changing appearance, keeping the Mac awake, a
> L55: - Ask Skywalk about what is on your screen by voice or text, get step-by-step guidance, or let it carry out tasks a
> L77: - **Tasks:** Turn on **Operate Apps by Asking** and grant Accessibility permission to let Skywalk press buttons, ch

## 星数曲线

```mermaid
xychart-beta
    title "jacklandrin/OnlySwitch 星数(近 24 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6090 --> 6141
    line [6094, 6097, 6098, 6099, 6103, 6106, 6107, 6112, 6113, 6115, 6116, 6121, 6122, 6121, 6122, 6123, 6125, 6126, 6131, 6134, 6135, 6137, 6136, 6136]
```

2026-12-04 6,094 → 2027-01-02 6,136（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `6902dc1e0d36` · [字段定义](../../DATASET.md)*
