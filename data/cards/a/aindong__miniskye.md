# aindong/miniskye

⭐ 40 · Kotlin · MIT · 推送 2026-12-17 · [GitHub](https://github.com/aindong/miniskye) · 个人维护

**用你选的模型操控 Android/iPhone 的手机 Agent**

用户以文字或语音下达任务，应用读取屏幕、模拟点击/输入/滑动，跨应用完成操作直至任务结束。机制上：等待屏幕稳定后截图并发送给视觉模型，模型以小型命令语言逐行返回指令即时执行；发送/支付/删除等风险操作在应用代码层面要求用户确认。支持 Claude/Codex 登录、API key、Ollama/vLLM 等开放模型，以及手机端 Gemma（实验性）。Android 需 Android SDK 与 Java 17，iOS 需 Xcode；两者均无法上架应用商店。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 截图+小型命令语言的 Agent 循环，逐行执行不等待回复结束
- 风险操作确认检查写在应用代码中而非仅靠提示词
- 模型可自选：Claude/Codex 登录、API key、开放模型或手机端 Gemma
- Android 悬浮窗跨应用操作，iOS 经 Dynamic Island 交互

## 适用场景

- 让手机自动完成加联系人、改设置等跨应用操作
- 语音下达并中途纠正任务（Android）
- 在模拟器/仿真器上做手机 Agent 研究

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Type a task or say it out loud. MiniSkye looks at the screen, taps, types and swipes through your apps until the tas
> L102: 3. The model answers in a small command language, such as `open Settings`, `tap Display & touch` or `type hello`. 

## 星数曲线

```mermaid
xychart-beta
    title "aindong/miniskye 星数(近 5 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25"]
    y-axis "stars" 30 --> 41
    line [31, 37, 39, 40, 40]
```

2026-12-19 31 → 2026-12-25 40（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8c850b37ba15` · [字段定义](../../DATASET.md)*
