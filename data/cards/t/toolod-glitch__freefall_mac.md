# toolod-glitch/freefall_mac

⭐ 7 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/toolod-glitch/freefall_mac) · 组织维护

**macOS 语音驱动的屏幕操作代理：说话即点击**

基于 Freefall（MIT）的 fork，为 macOS 提供 OpenAI Skydive 的开源替代：用户说话或打字，应用代为点击、输入与指向。屏幕流与语音输入喂给规划模型逐行生成命令，经安全门执行；支持 Dry-run/Background/Drive/Guide 四种模式。fork 的改动包括：内置 NVIDIA 免费模型接入、权限向导修复、设备端语音模型检测、忙碌网页可点击、按键回放等。要求 Apple silicon、macOS 14+，屏幕截图默认发送至所选模型提供商，无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音/文字驱动真实鼠标键盘操作，支持四种输入模式
- 本地 Whisper/Parakeet 设备端语音转写，语音不出机
- 即插即用多提供商：OpenAI/Anthropic/Gemini/OpenRouter/Ollama/LM Studio/vLLM 等
- 内置 NVIDIA 免费模型默认配置与本地密钥 Keychain 管理

## 适用场景

- 用语音指挥 Mac 完成设置、网页、应用内的操作流程
- Guide 模式下让 AI 在屏幕上标注步骤进行教学演示
- 无 API 订阅成本下用免费 NVIDIA key 试用电脑操作代理

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8:  A free, open source alternative to OpenAI Skydive for the Mac. Talk or type, and it clicks, types and points for yo
> L143:  How Freefall works: the screen stream and voice feed a planner model that writes one command per line, a fast dec
> L158: - **Any model.** One `vendor:model` string picks the planner: OpenAI, Anthropic, Gemini, OpenRouter, Ollama, LM St

## 星数曲线

```mermaid
xychart-beta
    title "toolod-glitch/freefall_mac 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-22"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-20 7 → 2026-12-22 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `adf1b2cb1654` · [字段定义](../../DATASET.md)*
