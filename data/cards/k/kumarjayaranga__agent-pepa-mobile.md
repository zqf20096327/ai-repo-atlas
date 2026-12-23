# kumarjayaranga/agent-pepa-mobile

⭐ 4 · HTML · MIT · 推送 2026-12-07 · [GitHub](https://github.com/kumarjayaranga/agent-pepa-mobile) · 个人维护

**让 Claude Code 读取屏幕并代操作安卓手机的语音 agent**

在 Android 手机本地 Termux + Ubuntu proot 内运行的 AI agent，以 Claude Code 为推理核心：无障碍服务把屏幕读成编号控件列表供 agent 定位，pepa-do 工具执行打开应用、点击、输入、滚动等动作，Vosk 离线唤醒词加声纹校验实现语音交互，本地网页提供 Control Room 聊天界面、任务队列、定时任务与一键停机。内置安全规则：不处理验证码/密码/支付应用，锁屏不执行操作。无预编译 APK，需自行用 Android SDK 与 JDK 17 构建。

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

- 无障碍服务以编号列表读取屏幕，单次读取约 0.6 秒
- pepa-do 单一工具执行打开/点击/输入/滚动并返回屏幕变化
- Vosk 离线唤醒词 + WebRTC AEC3 + Silero VAD 语音交互与声纹打断校验
- 内置安全规则与一键全停 Shut-down key

## 适用场景

- 让 agent 代为打开应用、点击与输入完成手机任务
- 按设定 limits 代回复指定 WhatsApp/短信/邮件会话
- 通过本地 Control Room 网页管理任务队列与定时任务

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Agent Pepa Mobile turns an ordinary Android phone into a smarter phone: an AI agent that sees the screen, taps, ty
> L17: - **Phone control without screenshots.** An Android accessibility service ("fast eyes and hands") reads the screen 
> L45: Requirements: Android 14 phone (built and tested on a Moto G04s, 4 GB RAM), Termux with an Ubuntu proot, Shizuku fo

## 星数曲线

```mermaid
xychart-beta
    title "kumarjayaranga/agent-pepa-mobile 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-23"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-19 4 → 2026-12-23 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `489d4451fc06` · [字段定义](../../DATASET.md)*
