# ramgopal99/saydo

⭐ 5 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/ramgopal99/saydo) · 个人维护

**开源语音电脑操作助手，替用户点击打字**

基于 Electron 的 Windows 桌面语音/文字 agent：屏幕顶部常驻 notch，用户语音或键入指令后，程序读取当前窗口的控件与截图（密码字段打码），由用户所选的 AI 决策下一步，经安全规则检查后由 C# Windows helper 执行点击与输入。提供 Practice/Show me/Do it 三种模式，风险操作需确认，密码字段永不输入。常用命令（开关应用、音量、提醒）不走 AI 直接执行。需 Node.js 22+ 从源码运行，暂无安装包，仅支持 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语音或文字驱动电脑：读屏→AI 规划→安全检查→执行点击/输入
- 三档执行模式（Practice 只看计划 / Show me 指示 / Do it 代操作）
- 自带非 AI 即时命令：开关应用、媒体键、音量、亮度、提醒计时
- 自带安全机制：风险操作先确认、密码字段打码、双击 Esc 停止

## 适用场景

- 用语音让电脑打开应用、网站、控制媒体播放
- 让 AI 代为操作网页和桌面界面完成日常任务
- 在 Claude Code/Codex/Cursor 中语音发起编程会话

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6:  The open-source voice agent that uses your computer for you.
> L17: Tell your computer what to do, by voice or by typing, in your own language. Saydo looks at the screen, makes a plan
> L19: It is free, it runs on your computer, and you bring your own AI: OpenAI, Claude, Gemini, Grok, OpenRouter, or a mod

## 星数曲线

```mermaid
xychart-beta
    title "ramgopal99/saydo 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-25"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-18 5 → 2026-12-25 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `31c720ef122d` · [字段定义](../../DATASET.md)*
