# sherwinvishesh/bungee

⭐ 857 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/sherwinvishesh/bungee) · [官网](https://sherwinvishesh.github.io/bungee/) · 个人维护

**可回退的桌面 AI 智能体：说话即自动操作你的应用**

面向 macOS 与 Linux 的开源桌面智能体：按住按键说出或输入整句任务，它读取当前窗口的控件后逐步点击与输入完成操作。每步执行前先记录状态与逆操作，Snap back 可撤销单步、整个任务或回退到任意步骤；发送、支付等不可逆操作先询问用户。模型可本地运行（数据不出机）或用云端模型加自有 key；语音在本机转文字。背景模式不动指针，Drive 模式占用真实指针。通过 npx 一键安装，Apache-2.0 许可，无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每步先记录可逆状态，Snap back 支持步级/任务级/任意步骤回退
- 53 个无需模型的即时命令，中位延迟 175 ms
- 6 种接入模型方式：本地 Ollama/LM Studio 或 OpenAI/Anthropic/Gemini/兼容服务器
- 代码级安全门（gate.ts）：密码字段永不输入，发送/支付/永久删除始终先询问

## 适用场景

- 说一句话让 AI 帮我批量重命名文件、填表单、订会议室
- AI 操作出错后一键把应用状态退回去
- 不想用鼠标，全程用键盘和语音完成桌面操作
- 让 Claude Code、Codex 等编码智能体通过它操作我的应用

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: Bungee is an open-source desktop agent for macOS and Linux. Hold a key and say what you want, or type it. It
> L10: reads the window you are working in, then clicks and types in your apps while you watch. Every step is
> L162: 2. **Ask.** The model replies with actions in a strict format, streamed, and Bungee runs each complete line in ord

## 星数曲线

```mermaid
xychart-beta
    title "sherwinvishesh/bungee 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 692 --> 872
    line [707, 857, 854, 854]
```

2026-12-30 707 → 2027-01-02 854（+147）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `62393e4aa9c4` · [字段定义](../../DATASET.md)*
