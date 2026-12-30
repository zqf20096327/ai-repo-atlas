# alzin/lucy-screen-agent

⭐ 14 · Dart · MIT · 推送 2026-12-05 · [GitHub](https://github.com/alzin/lucy-screen-agent) · [官网](https://github.com/alzin/lucy-screen-agent/releases/latest/download/lucy-latest.apk) · 个人维护

**给普通/不便动手的 Android 用户的屏幕感知语音操作 Agent**

Android 应用：语音输入转文本后，截取当前屏幕截图并读取无障碍树，将两者发送给 Gemini，模型返回单个下一步动作（tap/type/swipe/open_app 等），通过无障碍服务真实执行，循环最多 50 步，并以语音回复结果。点按按元素 ID 而非坐标。需屏幕录制与无障碍服务两项权限，API key 存于本机。仅支持 Android，提供 APK 安装或 Flutter 源码构建两种途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 截图 + 无障碍树双输入，模型按元素 ID 点按而非坐标
- 观察→决策→执行→再观察的 agentic 循环，每命令最多 50 步
- 英/日/阿三语支持，自动检测语言并切换 TTS/STT
- 自备 Gemini API key，无后端、无遥测、无账号

## 适用场景

- 开车时用语音回消息、切歌、导航
- 手部活动不便时让 AI 代为操作手机
- 替代无 API 的多步骤跨应用操作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L47: 4. 🤖 Send the screenshot **and** the UI tree to Google Gemini, which replies with a single next action
> L80: |🔄 **Agentic loop**|Observe → decide → act → re-observe, up to 50 steps per command.|

## 星数曲线

```mermaid
xychart-beta
    title "alzin/lucy-screen-agent 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-06", "2026-12-18", "2026-12-30"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-12-01 12 → 2026-12-30 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b32f5b30fb0e` · [字段定义](../../DATASET.md)*
