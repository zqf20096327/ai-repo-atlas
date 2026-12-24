# benkilcoyne10-dev/tactwell

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/benkilcoyne10-dev/tactwell) · [官网](https://tactwell.amplify.app) · 个人维护

**本地运行的个人助手：聊天、提醒、智能家居与健康数据**

运行在用户自己 PC 上、浏览器打开的个人助手，聚合聊天与语音、提醒与任务、智能家居控制（Home Assistant/Hue/Kasa/Tapo）、音乐控制（Spotify）和健康数据导入（Apple Health/WHOOP/Garmin）。回复由用户自己的 Anthropic API key 调用 Claude 产生，或通过 Ollama 用本地小模型；语音转文字在本地离线完成（Whisper base.en）。提供 Windows 一键安装包、PowerShell 脚本与源码运行方式，支持 Linux 和 Docker。处于早期 beta，安装未经代码签名，多数真实设备连接未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 聊天回复来自用户自己的 Anthropic API key，或经 Ollama 用本地免费模型
- 语音输入用内置 Whisper base.en 模型在本机离线转写
- 内置 demo house 可在未连接任何真实设备时试用智能家居功能
- 一键安装包自带私有 Python 与构建好的 dashboard，无需管理员账户

## 适用场景

- 在个人 PC 上用语音或文字管理提醒、任务和日程
- 通过 Home Assistant 或 Hue/Kasa/Tapo 用对话控制家中灯光插座
- 导入 Apple Health/WHOOP/Garmin 数据并询问睡眠、步数、锻炼情况
- 经 Tailscale 在手机浏览器上访问家中的助手

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5:  Replies come from Claude, on your own API key.
> L50: Replies come from Claude on your own API key, or from a free model on your PC through Ollama.

## 星数曲线

```mermaid
xychart-beta
    title "benkilcoyne10-dev/tactwell 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-10 3 → 2026-12-24 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `ad6ca010a552` · [字段定义](../../DATASET.md)*
