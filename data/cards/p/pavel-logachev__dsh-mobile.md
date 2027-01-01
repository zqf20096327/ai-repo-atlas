# pavel-logachev/dsh-mobile

⭐ 28 · Kotlin · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/pavel-logachev/dsh-mobile) · [官网](https://logachev.net/journal/deepseek-harness-s-telefona-android/) · 个人维护

**Android 手机端远程操控桌面 DeepSeek Harness agent 的客户端**

非官方 Android 应用，配合安装在电脑上的 DeepSeek Harness 插件使用：通过 HTTPS over Wi-Fi 或 Tailscale 从手机派发任务、附带照片与文件（最多 20 个附件/200 MiB）、实时阅读带语法高亮的 Markdown 回复、中途追加消息或 steer、回答 agent 提问并接收完成通知。内置 tinyasr 离线语音识别（en-ru-uk）与 Silero VAD，音频不上传云端；应用本身无云服务器，历史记录保存在电脑端。电脑端要求 Windows、Node.js 24、OpenSSL 3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线语音输入：tinyasr 引擎与 Silero VAD 打包进 APK，完全在手机 CPU 运行
- QR 码配对，经 Wi-Fi 或 Tailscale 连接，不暴露 DSH web 界面
- 支持 steer（下一步插入指令）、agent 问题卡片、任务完成/失败本地通知
- 一键离线交互演示模式，无需配对即可体验功能

## 适用场景

- 离开电脑时用手机给桌面 coding agent 派任务并跟进结果
- 通过语音口述任务，无需打字
- 在手机上审阅并回答 agent 运行中的提问或审批请求

## 场景标签

`编码 Agent` `语音识别` · 领域:编码与开发

## 证据(README 行号)

> L11: **Your DeepSeek Harness agent runs on your computer. From your Android phone you assign tasks by text or offline vo
> L19: Models, tools and subscriptions stay on the computer. DSH Mobile has no cloud server.
> L94: A companion plugin is installed on the computer. It opens a narrow API to the paired phone over a secure connection

## 星数曲线

```mermaid
xychart-beta
    title "pavel-logachev/dsh-mobile 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-31", "2027-01-01"]
    y-axis "stars" 20 --> 29
    line [21, 22, 23, 24, 25, 27, 28, 28]
```

2026-12-02 21 → 2027-01-01 28（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a02ec97b7306` · [字段定义](../../DATASET.md)*
