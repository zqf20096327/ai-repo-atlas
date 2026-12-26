# 885732789abc-max/Hakimi-Desktop-Pet

⭐ 6 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/885732789abc-max/Hakimi-Desktop-Pet) · 个人维护 · 中文 README

**面向 Windows 用户的 AI 桌宠，提供读屏吐槽与游戏弹幕陪伴**

基于 PySide6 的 Windows 桌面宠物应用，常驻桌面提供动画交互、聊天对话、F8 截屏读屏提问与 58 款游戏黑话弹幕库（本地 JSON 按需检索）。AI 接入为双模：模式 A 通过 OpenAI 兼容接口自接 API（OpenAI/Gemini/DeepSeek/硅基流动/OpenRouter/本地 Ollama）；模式 B 通过 HTTPS 隧道直连 Google Gemini 网页版并使用原生 MCP 工具链。另实现网易云音乐零侵入控制（SMTC+独立音频会话），5 套人格模式、8 套气泡皮肤可配置。提供绿色版 EXE 与源码两种运行方式；美术素材严禁商用，代码为 MIT 协议。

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

- 双模 AI 接入：OpenAI 兼容 API 与 Gemini 网页 MCP 可切换
- F8 截屏读屏与 58 款游戏黑话弹幕库（本地 JSON 检索）
- 网易云零侵入控制：独立音量调节与语音点播（control_music 工具）
- 5 套人格模式与 style-rule.txt 热更新自定义性格

## 适用场景

- 打游戏时让桌宠读屏并甩游戏黑话弹幕
- 本地 API Key 保存在本机的桌面 AI 聊天陪伴
- 不动网易云客户端的情况下语音/对话控歌调音量

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L42: ## 🧠 双模架构：自接 API × Google Gemini MCP
> L51: |**支持模型**|OpenAI / Gemini API / DeepSeek / 硅基流动 / OpenRouter / **本地 Ollama（免费）**|Google Gemini 网页版原生模型 + 联网搜索 + 原生 
> L27: - **🎮 内置 58 款游戏黑话 & 公式弹幕库**：覆盖《杀戮尖塔》《艾尔登法环》《黑神话：悟空》《英雄联盟》《CS2》《无畏契约》《原神》《崩铁》《绝区零》《鸣潮》《怪物猎人》《以撒的结合》《空洞骑士》《环世界》《泰拉瑞亚》

## 星数曲线

```mermaid
xychart-beta
    title "885732789abc-max/Hakimi-Desktop-Pet 星数(近 7 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 5, 6, 6]
```

2026-12-07 3 → 2026-12-26 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `42465320a4cf` · [字段定义](../../DATASET.md)*
