# leamariek/desktop-control

⭐ 15 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/leamariek/desktop-control) · 个人维护

**在桌面真实应用中代用户执行操作的 AI 控制层**

一个桌面自动化工具：用户按 Ctrl+Space 说出指令，由本机已登录的 Claude Code、Codex 或 Grok 程序在 Windows/Linux 的真实应用中执行操作，用墨滴动画标记位置。无需 API key、无自建服务器，直接复用用户已有的订阅计划。AI 以每行一个动作的方式返回，逐行立即执行。支持 Esc 双击立即停止、语音输入（音频发送到 OpenAI）。仅支持 Windows 10 (2004+)/11 与 X11 会话的 Linux，Wayland 不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 调用本机已登录的 Claude Code/Codex/Grok，无需 API key 与服务器
- 墨滴动画作为指针、光标、笔与注释的可视化反馈
- 按名称选择 AI：说 Codex/Claude/Grok 指定执行者
- 语音输入：Ctrl+Space 开麦，4 秒静音自动发送

## 适用场景

- 让 AI 在表格中搜索数据、填写公式并更新图表
- 让 AI 起草邮件回复并直接写入邮件窗口
- 在文件管理器中重命名文件、在 Excel 中求和

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4:  Press Ctrl+Space and say what you want. Claude, Codex or Grok does it in the apps on your Windows or Linux desktop,
> L12: It runs the Claude Code, Codex or Grok program already signed in on your computer. No API key, and no server of our
> L42: You need Claude Code, Codex or Grok, signed in with your own plan. No administrator or root rights needed.

## 星数曲线

```mermaid
xychart-beta
    title "leamariek/desktop-control 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-21", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 11 --> 16
    line [12, 13, 14, 15, 15]
```

2026-12-18 12 → 2026-12-30 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `2d8409ccab2c` · [字段定义](../../DATASET.md)*
