# zeative/joki

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/zeative/joki) · [官网](https://joki.kejaa.id) · 组织维护

**语音控制的桌面操作 agent：说话即代替点击操作应用**

基于 Rust 与 Tauri 构建的跨平台语音 agent，用户按快捷键说出需求，它在 Blender、Inkscape、FreeCAD、邮件、Excel 等本地应用中逐步执行直至完成。机制：自选 AI 模型作为大脑、每步截取窗口画面供模型决策、简单操作本地执行不调用模型、支持 40 种语言、三种确认模式（Manual/Auto/Full control）并屏蔽密码管理器与银行类应用。提供 Mac/Windows/Linux 安装包，本地语音识别可选 Whisper，无需账号与服务器。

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

- 语音输入驱动真实鼠标与键盘操作本地应用
- 可接入 Claude Code/Codex/OpenCode 登录态，无需 API key
- 本地语音识别模型（64 MB–1.4 GB），语音不出本机
- Manual/Auto/Full control 三级确认模式与银行应用屏蔽清单

## 适用场景

- 用一段话让 AI 在 Blender/Photoshop 等软件中完成建模或修图
- 口述指令完成填表、订座、发邮件等跨窗口操作
- 完全本地运行模型，处理不便联网的桌面任务

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L4:  Press a shortcut and say what you need. Joki works in your apps until it is done, with the AI you choose.
> L82: |**AI**|Claude Code, Codex, OpenCode, Claude, OpenAI, Gemini, Cerebras, Groq, OpenRouter, Ollama, LM Studio or your
> L180: The model you chose is the one that thinks. Joki is its eyes and hands, so it also works in apps nobody has prepar

## 星数曲线

```mermaid
xychart-beta
    title "zeative/joki 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `eedf454fec2e` · [字段定义](../../DATASET.md)*
