# pavel-logachev/dsh-mobile

⭐ 27 · Kotlin · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/pavel-logachev/dsh-mobile) · [官网](https://logachev.net/journal/deepseek-harness-s-telefona-android/) · 个人维护

**Android 客户端：通过手机向桌面 DeepSeek Harness agent 派任务**

非官方的 DeepSeek Harness 配套 Android 应用：agent 与模型留在电脑上运行，手机端通过 Wi-Fi 或 Tailscale 与电脑上的配套插件通信，可发送文字或离线语音任务、附照片与文件、实时阅读语法高亮回复、回答 agent 提问、追加消息进行 steer、停止运行并接收本地通知。语音识别使用打包在 APK 内的 tinyasr 模型与 Silero VAD，完全在本机 CPU 运行、不上传云端。应用本身无云服务器；功能可用性取决于宿主上报的 capability，需与插件同版本升级。许可证由 MIT 改为 GPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 打包 tinyasr（en-ru-uk）离线语音听写与 Silero VAD，零云端上传
- QR 码配对，经 Wi-Fi 或 Tailscale 连接电脑上的插件
- Markdown/代码块语法高亮回复、图片查看与文件收发（单条最多 20 个附件/200 MiB）
- Steer、agent 提问应答、任务队列与完成/失败/待回答本地通知

## 适用场景

- 离开电脑时用手机给桌面 coding agent 派活并跟进结果
- 无网或隐私敏感环境下用离线语音输入任务
- 在 agent 运行中追加指令或回答其提问

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: **Your DeepSeek Harness agent runs on your computer. From your Android phone you assign tasks by text or offline vo
> L103: The phone is only a client: the agent keeps working after you close the app. The main conversation history is stor
> L105: The Android client is written in Kotlin and Jetpack Compose; the plugin runs on Node.js. Your own relay is an opti

## 星数曲线

```mermaid
xychart-beta
    title "pavel-logachev/dsh-mobile 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-17", "2026-12-19"]
    y-axis "stars" 17 --> 28
    line [18, 19, 20, 21, 22, 23, 24, 25, 27]
```

2026-11-20 18 → 2026-12-19 27（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ba6195582c27` · [字段定义](../../DATASET.md)*
