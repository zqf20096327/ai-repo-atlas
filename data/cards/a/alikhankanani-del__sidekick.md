# alikhankanani-del/sidekick

⭐ 3 · Swift · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/alikhankanani-del/sidekick) · 个人维护

**macOS 屏幕旁的语音 AI 伴侣：提问、指点和代点击**

一个 Swift 编写的 macOS 菜单栏应用，常驻光标旁：按住 ⌃⌥ 说出问题，它读取当前屏幕内容并用语音回答，以飞出的指针或圈选指向屏幕元素，可代为点击。支持选中文本/鼠标下元素作为"this"指代，Option 双击唤出聊天条，可在光标处输入文字（不按回车），"Sidekick agent" 可执行带风险确认的后台任务。后端可选 Gemini+Groq 免费额度、本地 Ollama 模型、或已有的 Claude/ChatGPT 套餐；密钥存于 macOS Keychain。需 macOS 14+ 与 Apple silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按住 ⌃⌥ 语音提问，读取屏幕并语音回答
- 指针飞行/圈选指向屏幕元素，可代为点击
- 多后端：Gemini+Groq、本地 Ollama、Claude/ChatGPT CLI，断网回退本地模型
- 风险操作前弹卡确认，⌘Esc 一键停止全部

## 适用场景

- 看到报错弹窗时直接问"这个错误是什么意思"
- 找不到系统设置项时让它指出位置
- 口述让它代写当前光标处的回复文字
- 无显示器外设不便时用文字聊天条交互

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5:  An AI companion that lives next to your cursor on the Mac.
> L19: - **Talk to your screen.** Hold **⌃⌥** (Control + Option) and ask "what does this error mean?" or "where do I turn 
> L26: - **Runs free.** Use free API tiers (Gemini, Groq), a fully local model (Ollama), or the Claude / ChatGPT plan you 

## 星数曲线

```mermaid
xychart-beta
    title "alikhankanani-del/sidekick 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ec26a51aae18` · [字段定义](../../DATASET.md)*
