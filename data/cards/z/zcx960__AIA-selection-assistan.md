# zcx960/AIA-selection-assistan

⭐ 61 · TypeScript · MIT · 推送 2026-11-13 · [GitHub](https://github.com/zcx960/AIA-selection-assistan) · 个人维护 · 中文 README

**系统全局 AI 划词助手：划词、截图识图、接自定义 LLM API**

常驻菜单栏/系统托盘的 Electron 桌面工具，在任意应用中选中文本后弹出悬浮工具栏，触发翻译、解释、总结、润色等动作，润色结果可一键替换回原文位置（限 Windows x64）。内置区域截图（标注、钉图、AI 识图）与区域录屏（H.264 MP4、无声音）。模型接入 OpenAI-compatible endpoint、Anthropic 官方 API，或经 ACP stdio 调用本机 Agent（自动发现约 30 类 CLI 入口）；支持多套 API 模板、流式输出、思维链显示与联网搜索。支持 macOS 与 Windows，安装包未做代码签名，Linux 未正式支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 划词悬浮工具栏：内置与自定义动作，可绑定模型与快捷键
- OpenAI-compatible / Anthropic / ACP stdio 三类接入方式，多套 API 模板
- 内置区域截图与 AI 识图，截图可钉在桌面并缩放调透明度
- 区域录屏输出 H.264 MP4，最高 4K/30fps，单次最长 60 分钟

## 适用场景

- 在任意应用里选中文字后直接翻译、总结、润色
- 截屏交给 AI 识图并把结果带进对话追问
- 复用本机已登录的 Agent 的模型能力
- 通过替换按钮把润色结果写回原文位置，免去复制粘贴

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L20: AIA划词助手是一个常驻菜单栏 / 系统托盘的小工具。在任意应用里选中一段文字，旁边会浮出一条工具栏，点一下就能翻译、解释、总结、润色、搜索、复制或朗读；不想用工具栏，也可以走全局快捷键。工具栏动作可以新增、重命名、换图标、改提示
> L28: 模型这边可接 **OpenAI-compatible**（自建 endpoint、OpenAI、DeepSeek、月之暗面、智谱、各类第三方代理都行）、**Anthropic** 官方 API，或通过 **ACP stdio** 
> L58: - 新增本地 Agent / ACP：自动识别常见的 Claude Code、Codex、CodeBuddy、Pi、Antigravity、Gemini CLI、Copilot、Cursor、OpenCode、Qwen、Kimi、

## 星数曲线

```mermaid
xychart-beta
    title "zcx960/AIA-selection-assistan 星数(近 8 点)"
    x-axis ["2026-11-14", "2026-11-20", "2026-11-25", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-13"]
    y-axis "stars" 54 --> 62
    line [55, 56, 57, 58, 59, 60, 61, 61]
```

2026-11-14 55 → 2026-12-13 61（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `5e58ebf36fa3` · [字段定义](../../DATASET.md)*
