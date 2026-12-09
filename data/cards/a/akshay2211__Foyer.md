# akshay2211/Foyer

⭐ 4 · Kotlin · GPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/akshay2211/Foyer) · [官网](https://foyerlauncher.com) · 个人维护

**全离线 AI 助手的极简文本 Android 启动器**

Foyer 是一款 Android 主屏启动器：纯文本应用列表、无图标网格、无小组件，集成一个完全在手机本地运行的自然语言助手——语音或输入指令即可执行操作，无服务器、无账号、飞行模式下功能不变。AI 管线分两层：确定性路由先处理明确指令，其余交给本地 LLM（经 MediaPipe 运行，模型 .task 文件由用户自选下载，内置不附带权重）。另提供模糊搜索、别名、时钟主题、屏幕时间限制等功能。安装途径为 Google Play 或 GitHub Release 的 APK，源码构建需 JDK 17+ 与 Android Studio。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言助手完全本地运行，无网络调用、无账号
- 两级 AI 管线：确定性路由优先，本地 LLM 作语义回退
- Bring-your-own-model：粘贴 MediaPipe .task 模型链接即可本地运行
- 屏幕时间统计、应用限制、专注模式等自控功能

## 适用场景

- 想在 Android 启动器里用不联网的语音/文字助手
- 偏好纯文本极简主屏并快速搜索应用
- 需要按应用设定每日使用限制和专注模式

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L11: Foyer is a minimal home screen in the spirit of Niagara Launcher and
> L13: plus the thing neither has: a natural-language assistant that runs **entirely
> L26:  Voice or typed — "turn on wifi and open spotify" just happens. Obvious commands resolve instantly in deterministic

## 星数曲线

```mermaid
xychart-beta
    title "akshay2211/Foyer 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-09"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-02 4 → 2026-12-09 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `c47fa1b3b69e` · [字段定义](../../DATASET.md)*
