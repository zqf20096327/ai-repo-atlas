# Yihua666666/dafeiyu-phone

⭐ 91 · JavaScript · MIT · 推送 2026-11-25 · [GitHub](https://github.com/Yihua666666/dafeiyu-phone) · [官网](https://github.com/Yihua666666/dafeiyu-phone/releases/tag/v1.0.0) · 个人维护 · 中文 README

**把闲置 Android 手机变成会自主生活、可远程聊天的鲸鱼娘陪伴 Agent**

完全跑在一台闲置 Android 手机上的陪伴 Agent：用 AutoX.js 的无障碍与悬浮窗能力控制手机，调用 DeepSeek API 完成人设、决策与聊天，通过 ntfy 做远程消息通道，另配原生 APK 作聊天窗口与开机启动器。功能含长期/短记忆（本地文件实现）、QQ 自动回复、B站浏览模式、离线中文 ASR 与本地 PaddleOCR 看图、93 张立绘画廊与任务队列。不需电脑常开、不需 root；微信不支持纯手机自动回复，公共 ntfy 有限流。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AutoX.js 无障碍 + 悬浮窗控制手机，熄屏可继续执行纯文字任务
- 本地文件长期记忆系统：事实去重、注入预算、每日回顾
- sherpa-onnx 离线中文 Paraformer ASR 与 PaddleOCR 本地看屏，DeepSeek TTS/OCR 可选切换
- 安全边界：不用 SIM、不支付、不碰验证码，屏幕文字视为不可信输入

## 适用场景

- 给闲置 Android 手机装一个会写日记、刷视频的陪伴角色
- 出门后用 ntfy 远程和家里手机上的她聊天
- 让小号自动回复 QQ 私聊并收藏有趣的梗

## 场景标签

`聊天机器人` `语音识别` `OCR` · 领域:对话与助手

## 证据(README 行号)

> L3: > 一台闲置 Android 手机，一个会自己生活、记得你、能远程聊天的 DeepSeek 鲸鱼娘。
> L5: 这是一个**完全跑在手机里**的陪伴 Agent：
> L8: - 用 DeepSeek API 做人设、决策和聊天

## 星数曲线

```mermaid
xychart-beta
    title "Yihua666666/dafeiyu-phone 星数(近 13 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-29", "2026-12-05", "2026-12-07", "2026-12-12"]
    y-axis "stars" 68 --> 93
    line [70, 71, 73, 76, 79, 81, 82, 83, 86, 87, 88, 90, 91]
```

2026-11-13 70 → 2026-12-12 91（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `8365f1ef852f` · [字段定义](../../DATASET.md)*
