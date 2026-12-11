# Shikasar7/CicaTavern

⭐ 147 · JavaScript · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/Shikasar7/CicaTavern) · [官网](https://github.com/Shikasar7/CicaTavern/releases/latest) · 个人维护

**为角色扮演玩家运行酒馆角色卡的本地客户端，自带配图与朗读**

CicaTavern 是一个导入并运行 SillyTavern 角色卡的播放器类客户端：用户提供自己的模型 API（DeepSeek、OpenRouter、Anthropic、OpenAI、Gemini、本机 Ollama 等），程序把角色卡、世界书和预设放进固定前缀、每轮只追加，以获得九成以上的缓存命中；压缩掉的旧剧情记入记忆簿并在再次提及时召回。提供视觉小说画面、掷骰与回合制规则、一键配图（OpenAI 兼容接口/Gemini/NovelAI/ComfyUI/SD WebUI）、分角色朗读、引导式角色卡创作（导出 PNG 兼容 SillyTavern）。Windows 提供 zip 免安装运行，Mac/Android/iPhone 见使用说明；游戏规则模式标注为开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 固定前缀+逐轮追加的提示结构，长对话缓存命中超 90%
- 兼容 SillyTavern 角色卡、世界书、预设、正则、MVU 变量与状态栏，对话记录可直接导入
- 记忆簿保存旧剧情的人物、约定与伏笔，不破坏缓存且无需额外接口
- 引导式角色卡创作，导出 PNG 可在 SillyTavern 中使用

## 适用场景

- 导入已有的 SillyTavern 角色卡，用自己的 API 继续跑长剧情
- 在手机上通过安卓版或浏览器链接进行角色扮演对话
- 逐步引导生成一张带世界书、开场白和状态栏的完整角色卡
- 为剧情生成风格一致的插图并分角色朗读对白与旁白

## 场景标签

`聊天机器人` `图像生成` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L7: **An agent-style player for SillyTavern character cards.** Import the character cards, world books and presets you a
> L11: - **SillyTavern-compatible**: cards, world books, presets, regex, MVU variables and status bars work as imported.
> L16: Runs on Windows, Mac, Android and iPhone, in English or Simplified Chinese, and everything stays on your own device

## 星数曲线

```mermaid
xychart-beta
    title "Shikasar7/CicaTavern 星数(近 25 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 74 --> 153
    line [80, 83, 88, 89, 95, 98, 101, 102, 104, 105, 106, 107, 109, 111, 112, 116, 119, 121, 125, 128, 129, 138, 142, 147, 147]
```

2026-11-12 80 → 2026-12-11 147（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `c4870aa20181` · [字段定义](../../DATASET.md)*
