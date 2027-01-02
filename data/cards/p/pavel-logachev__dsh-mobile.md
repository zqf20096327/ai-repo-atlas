# pavel-logachev/dsh-mobile

⭐ 28 · Kotlin · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/pavel-logachev/dsh-mobile) · [官网](https://logachev.net/journal/deepseek-harness-s-telefona-android/) · 个人维护

**Android 客户端：手机远程操控电脑上的 DeepSeek Harness 编码代理**

由 Pavel Logachev 独立开发的非官方项目，包含 Android 客户端与 Windows 宿主机插件两部分。插件在电脑端开放受限 API，手机端通过 HTTPS（Wi-Fi 或 Tailscale）配对连接，可下达文本或离线语音任务、附加照片与文件、实时阅读带语法高亮的回复、回答代理提问并接收完成通知。模型与订阅留在电脑端，应用本身无云服务器；APK 内捆绑 tinyasr 离线语音识别与 Silero VAD，全程在手机 CPU 上运行。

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

- APK 内捆绑 tinyasr 离线语音识别（俄/英/乌克兰语）与 Silero VAD，零云上传
- 新对话可选择模型与推理力度，按会话保存选择
- 聊天统计：上下文占用、token、缓存命中、轮次、耗时与回复速度
- 一键交互式离线演示，无需配对电脑即可体验界面

## 适用场景

- 离开电脑时用手机给编码代理派活并跟进结果
- 通过离线语音口述任务，不依赖云端转写
- 在手机上实时查看代理回复、回答其提问并审批等待事项

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: **Your DeepSeek Harness agent runs on your computer. From your Android phone you assign tasks by text or offline vo
> L107: A companion plugin is installed on the computer. It opens a narrow API to the paired phone over a secure connectio
> L118: The Android client is written in Kotlin and Jetpack Compose; the plugin runs on Node.js. Your own relay is an opti

## 星数曲线

```mermaid
xychart-beta
    title "pavel-logachev/dsh-mobile 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-31", "2027-01-02"]
    y-axis "stars" 21 --> 29
    line [22, 23, 24, 25, 27, 28, 28]
```

2026-12-03 22 → 2027-01-02 28（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `150cc0c9ac65` · [字段定义](../../DATASET.md)*
