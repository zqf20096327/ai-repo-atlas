# heyiamrado/PilotDive

⭐ 3 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/heyiamrado/PilotDive) · 个人维护

**Windows 开源语音/文字控制电脑的 agent，自称 ChatGPT Skydive 替代品**

面向 Windows 的桌面 AI 助手：用户通过语音或文本下达指令，程序读取按钮与文本（Windows UI Automation）、按需截图，交由所选模型规划并执行点击、输入、打开应用、运行命令等操作。支持 Claude/OpenAI/任意 OpenAI 兼容 API（含本地 Ollama 等），语音在本机转文字；带消费限额、危险操作确认、技能记忆与二次检查机制。提供安装包与源码安装，密钥存于 Windows Credential Manager。仅支持 Windows，英语语音效果最佳。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语音或文本控制鼠标、键盘与应用，本地语音转文字
- 支持 Claude/OpenAI/任意 OpenAI 兼容 API，含 Ollama 本地模型
- 执行前确认机制与 Esc 双击紧急停止、每日消费限额
- 记忆自定义指令与习得技能，可在设置中查看删除

## 适用场景

- 语音打开应用、搜索、建文件夹等日常电脑操作
- 让 agent 批量整理桌面文件或截裁图片
- 喊口令一键启动工作环境（VS Code、浏览器等）
- 用本地模型离线驱动电脑操作以保持数据不出机

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L4:  Talk or type, and it clicks, types, opens apps and runs commands for you, with the AI model you choose.
> L16: - **Your choice of AI.** Use Claude, OpenAI, or any server with an OpenAI-compatible API, including models on your 
> L63: **Custom** covers servers such as Ollama, LM Studio, vLLM, llama.cpp, OpenRouter, Groq, Together and DeepSeek. For 

## 星数曲线

```mermaid
xychart-beta
    title "heyiamrado/PilotDive 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `335f352dd7ed` · [字段定义](../../DATASET.md)*
