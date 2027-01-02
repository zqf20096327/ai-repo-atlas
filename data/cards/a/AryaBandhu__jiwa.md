# AryaBandhu/jiwa

⭐ 541 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/AryaBandhu/jiwa) · [官网](https://www.instagram.com/aru_code/) · 个人维护

**开源语音桌面代理：用印地/英语/混语声控 Windows 与 Mac**

基于 Electron 的桌面应用，通过唤醒词 "Hey Jiwa"（Windows 本地语音识别）后以印地语、英语或 Hinglish 语音执行桌面操作：打开应用、滚动点击、输入笔记、排列窗口、截图保存、Gmail 邮件确认发送等。连接 Gemini、OpenRouter、OpenAI、DeepSeek 等 API key 驱动，屏幕与语音仅在会话期间发送给所选服务商；危险操作（删除、发送、支付等）前请求确认，Esc 可随时中止。提供 Windows/macOS 安装包，可源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 唤醒词 "Hey Jiwa" 由 Windows 本地语音识别，唤醒前音频不出本机
- 支持印地语、英语、Hinglish 语音控制浏览、点击、排窗、截图等操作
- API key 经系统安全存储加密留在本机
- 永久删除/发送/支付等操作前请求确认，Esc 中止任务

## 适用场景

- 双手不便时用语音完成浏览、点击与窗口操作
- 口述在 Notepad 里记笔记并保存截图
- 语音安排 Chrome 与 Notepad 并排布局
- 语音确认 Gmail 邮件草稿发送

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Control your Windows PC or Mac by voice in **Hindi, English or Hinglish**.
> L28: - **Browse** — “Naye tab mein YouTube kholo.” → “Aadha page neeche scroll karo.”
> L59: |Gemini|Limited free tier|Google AI Studio|

## 星数曲线

```mermaid
xychart-beta
    title "AryaBandhu/jiwa 星数(近 15 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 594
    line [10, 139, 231, 350, 400, 433, 459, 480, 493, 505, 514, 532, 533, 541, 541]
```

2026-12-18 10 → 2027-01-02 541（+531）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `636423553315` · [字段定义](../../DATASET.md)*
