# kingcharleslzy-ai/deepfall

⭐ 15 · Swift · MIT · 推送 2026-12-20 · [GitHub](https://github.com/kingcharleslzy-ai/deepfall) · [官网](https://github.com/kingcharleslzy-ai/deepfall/releases/latest) · 个人维护 · 中文 README

**Mac 语音驱动电脑操作 Agent，按快捷键让 DeepSeek 跨应用替你干活**

面向 Mac 用户的桌面自动化 Agent 应用：按 ⌥ 空格语音或打字下达指令，模型读取屏幕截图与控件信息，跨应用点击、输入、核对完成任务。关键机制包括本机视觉识别预先标注可点击坐标、后台点击减少前台打扰、用户触碰目标应用即礼让暂停、独立后台进程与日常 DSH 隔离、零监听端口。限制：实验版，复杂界面可能出错，长任务需数分钟，需 macOS 15.4+，模型调用可能产生 DeepSeek API 费用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语音/文字指令驱动跨应用桌面操作，含点击、输入、读屏问答
- 本机文字识别预标坐标，支持自绘界面与网页画布点击
- 用户在目标应用操作时自动暂停礼让，停手后重读窗口再继续
- 提供 .dmg 与命令行两种安装方式，新手引导自动装好后台

## 适用场景

- 用一句话让它在浏览器和 WPS 间搜图做 PPT
- 口述让计算器算账并填入文本编辑
- 让它整理下载文件夹并批量改办公文件
- 读屏问答：问当前窗口表格里的数据

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  按一下 ⌥ + 空格 ，说句话。DeepSeek Flash 看着你的屏幕，跨应用替你把事做完。
> L11: - **说人话就行。** 按快捷键直接开口，或点一下小窗打字。Chrome、WPS、Finder 和其他桌面应用，它自己点、自己输、自己核对。
> L95: 把模型接上截图和鼠标，谁都能做。难的是让 DeepSeek Flash 点得准、跑得快、不添乱。Deepfall 为此做了这几件事：

## 星数曲线

```mermaid
xychart-beta
    title "kingcharleslzy-ai/deepfall 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 6 --> 16
    line [7, 12, 15]
```

2026-12-19 7 → 2026-12-21 15（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `af8fe1d61722` · [字段定义](../../DATASET.md)*
