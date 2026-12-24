# pavel-logachev/dsh-mobile

⭐ 27 · Kotlin · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/pavel-logachev/dsh-mobile) · [官网](https://logachev.net/journal/deepseek-harness-s-telefona-android/) · 个人维护

**用 Android 手机远程控制桌面 DeepSeek Harness agent 的客户端**

非官方 Android 客户端，配套桌面插件（Node.js）将本机 DeepSeek Harness agent 暴露为受控 API：手机端可按项目查看会话、以文本或离线语音下达任务、上传照片与文件、实时阅读带语法高亮的回复、在 agent 运行中插入消息（steer）、回答 agent 提问并接收任务结果通知。模型与订阅留在电脑侧，应用本身无云服务器；连接走 Wi-Fi、Tailscale 或自建 relay。支持 Android 8.0+，通过 RuStore 或签名 APK 安装，需与插件同版本升级。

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

- 内置 tinyasr 离线语音输入（en-ru-uk）与 Silero VAD，全程本地运行
- 支持 steer：agent 运行中在下一步插入消息而无需中断当前轮
- 二维码配对，经 Wi-Fi/Tailscale 或自建 relay 连接，无云端服务
- agent 提问卡片、任务结果通知与队列管理

## 适用场景

- 在手机上给家里/工位的编程 agent 派任务并跟踪进度
- 无网络上传环境下用离线语音口述任务
- agent 运行中通过 steer 临时纠偏或补充指令

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L11: **Your DeepSeek Harness agent runs on your computer. From your Android phone you assign tasks by text or offline vo
> L103: The phone is only a client: the agent keeps working after you close the app. The main conversation history is stor
> L105: The Android client is written in Kotlin and Jetpack Compose; the plugin runs on Node.js. Your own relay is an opti

## 星数曲线

```mermaid
xychart-beta
    title "pavel-logachev/dsh-mobile 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-24"]
    y-axis "stars" 19 --> 28
    line [20, 21, 22, 23, 24, 25, 27, 27]
```

2026-11-25 20 → 2026-12-24 27（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `692aacbf314b` · [字段定义](../../DATASET.md)*
