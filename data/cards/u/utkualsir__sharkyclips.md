# utkualsir/sharkyclips

⭐ 46 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/utkualsir/sharkyclips) · [官网](https://utkualsir.github.io/sharkyclips-site/) · 个人维护

**本地运行的视频转短视频剪辑器：自动选段、加字幕并发布**

桌面应用：拖入视频文件或粘贴 Kick、Twitch、YouTube 链接后，自动寻找精彩片段、裁成 9:16 并生成字幕、屏蔽脏话、撰写标题，用户勾选后一键分享到 YouTube（TikTok/Instagram 为预填上传页）。语音识别、标题生成与视频剪辑均在本地 PC 运行，首次安装时按硬件下载匹配的 AI 组件，之后可离线工作。支持英雄联盟/Delta Force 等游戏对局数据定位片段、Telegram 手机审批、应用内更新；Windows 提供安装包，macOS 提供脚本安装，Linux 仅可从源码运行，不接受 PR 贡献。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地完成语音识别、标题生成与剪辑，视频不上传服务器
- 12 语言字幕、标题与脏话屏蔽，支持按频道风格生成标题
- 英雄联盟/Delta Force 对局数据与 13 款游戏屏幕识别（beta）定位片段
- 内置 OBS 录像文件夹监听与 Telegram 手机审批

## 适用场景

- 把长直播录像自动切成可直接发布的 Shorts
- 游戏玩家按击杀/团战等事件快速生成精彩集锦
- 本地处理视频，隐私优先，避免上传原始素材

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L34: 2. **Clips appear.** SharkyClips finds the best moments, cuts them to 9:16 with captions, bleeps
> L42: No account, no subscription, no watermark and no clip limits. Speech recognition, the AI that writes
> L121: 1. Download **SharkyClips-Setup-1.2.108.exe** with the button above (about 390 MB).

## 星数曲线

```mermaid
xychart-beta
    title "utkualsir/sharkyclips 星数(近 16 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-18"]
    y-axis "stars" 12 --> 49
    line [15, 20, 23, 24, 28, 32, 37, 38, 40, 41, 42, 43, 44, 45, 46, 46]
```

2026-11-19 15 → 2026-12-18 46（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `39a363f96cf7` · [字段定义](../../DATASET.md)*
