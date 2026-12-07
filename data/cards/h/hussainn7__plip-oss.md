# hussainn7/plip-oss

⭐ 47 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/hussainn7/plip-oss) · 个人维护

**驻留 Mac 刘海区的屏幕感知 AI 助手，代你点击操作**

驻留在 MacBook 刘海区的桌面 AI 助手：按住快捷键提问后，读取屏幕截图与界面控件清单，逐步指点点击位置并可代为执行操作（Spotlight、AppleScript、Shortcuts、Accessibility），涉及购买/发送/删除等动作需用户确认并支持撤销。模型接入用户已有的 Claude/ChatGPT/Cursor/Gemini 账号或本地 Ollama/LM Studio；本地保留屏幕映射、操作日志与撤销历史。macOS 提供签名安装包（13+，Apple Silicon），Windows 处于公开 beta，支持脚本从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 屏幕控件映射：列出真实 UI 控件，纯文本模型也能指向可点击对象
- 敏感动作（购买/发送/删除）先展示计划并等待确认，带撤销历史
- 演示一次即可保存为可复用技能（Teach it once）
- 支持接入本地 Ollama/LM Studio，数据不出本机

## 适用场景

- 让 AI 一步步指点完成陌生软件里的操作
- 自然语言整理桌面文件、查找并打开文档
- 任意应用内全局听写输入
- 把重复性任务教成技能后一句话复跑

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L6:  Hold control option and ask. Plip sees your screen, shows you where to click,
> L61: |**Claude** Pro or Max|Claude Code, with a browser sign-in|
> L66: |A model on your Mac|Ollama or LM Studio|

## 星数曲线

```mermaid
xychart-beta
    title "hussainn7/plip-oss 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-26", "2026-12-06", "2026-12-07"]
    y-axis "stars" 36 --> 48
    line [37, 39, 40, 42, 44, 45, 46, 47, 47]
```

2026-11-07 37 → 2026-12-07 47（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `1f346ff98187` · [字段定义](../../DATASET.md)*
