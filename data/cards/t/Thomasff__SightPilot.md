# Thomasff/SightPilot

⭐ 4 · C# · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Thomasff/SightPilot) · 个人维护 · 中文 README

**开源 Windows 桌面助手：语音/文字指挥 AI 操作电脑，可随时改口**

面向 Windows 11 用户的桌面自动化助手：双击 Ctrl 后以语音或文字下达任务，AI 通过读取屏幕控件文本与截图理解界面并操作鼠标键盘完成工作。关键机制包括执行中随时插话修改（丢弃过期动作继续执行）、本地监测屏幕等待条件、本地代码检查的安全规则（发送/删除/安装前确认）、偏好与流程记忆，以及本地运行的语音识别。使用自有的 OpenAI 兼容 API key 按调用量计费；安装包未签名，Smart App Control 开启的机器暂不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 执行中可插话修改，过期动作即时丢弃并从断点继续
- 本地监测屏幕等待条件，多数等待不消耗 token
- 本地代码在每次点击/按键前校验自定义安全规则
- 语音识别本地运行，无需独立 GPU

## 适用场景

- 用语音指挥它写邮件、整理表格、制作幻灯片
- 让它盯着安装任务，完成后自动打开应用
- 无人值守时监控页面状态并在条件满足后继续任务
- 批量修改已打开的 Excel/PowerPoint 文件

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L17: SightPilot understands what is on the screen and can use the mouse and keyboard. Double-tap `Ctrl`, say or type wha
> L5: Works with DeepSeek and other vision models that offer an OpenAI-compatible API, using your own key.
> L33: - **Safeguards and custom rules** — Asks before sending, deleting or installing. For messages, it shows the recipie

## 星数曲线

```mermaid
xychart-beta
    title "Thomasff/SightPilot 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-28 4 → 2026-12-31 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c0250750b466` · [字段定义](../../DATASET.md)*
