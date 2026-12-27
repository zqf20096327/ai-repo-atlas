# starixs/StarDive

⭐ 922 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/starixs/StarDive) · [官网](https://starixs.github.io/StarDive/) · 组织维护 · 中文 README

**用中文语音控制 Mac 和 Windows 的开源桌面 Agent 框架**

面向 macOS 与 Windows 的中文语音桌面控制框架：按下快捷键说出指令，系统进行语音识别、屏幕理解并规划操作，支持后台静默执行（原生 AX/进程事件）与前台真实键鼠投递两种模式，含 10 秒声纹、执行留痕、单应用共享边界、双击 Esc 停止等安全机制。提供开源自编译版（免登录、自配密钥或本地模型）与官方发行版（锐识账号登录、内置豆包 Seed 模型）两种形态，并通过 MCP 暴露 11 个工具供外部 Coding Agent 调用。新增代码采用 PolyForm Noncommercial 非商业许可。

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

- 后台/前台双模式：原生 AX 静默执行或真实键鼠投递，Esc 随时接管
- 全量执行留痕与单应用共享边界，敏感字段加密
- 支持自有密钥云端模型、本地 Ollama/LM Studio/vLLM 及 OpenAI 兼容接口
- 本地离线转写可选用 Qwen3-ASR / SenseVoice / 本机 Whisper

## 适用场景

- 用中文语音让电脑完成输入、点击、搜索等桌面操作
- 授权 Agent 代点代输前先让它指出按钮、预演步骤
- 只想共享单个应用窗口、把鼠标留在自己手里的安全试用
- 通过 MCP 让外部 Coding Agent 调用桌面观察与操作工具

## 场景标签

`Agent 框架` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L1: StarDive · Mac 和 Windows 中文语音助手
> L29:  macOS Swift Metal 32×32 帧差 + Windows 30fps 本地采样，按需 2048px 抓拍与 16px 防打转。 开源自编译版免登录即可使用全云端自有密钥（支持自定义 Base URL）、本地 Ol
> L40: |**云端模型**|默认「自有密钥 / 本地模型 / 自定义」：火山方舟、千问、DeepSeek、OpenAI、Anthropic、Gemini、OpenRouter（均支持自定义模型 ID 与 Base URL）|内置通过锐识调

## 星数曲线

```mermaid
xychart-beta
    title "starixs/StarDive 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 1009
    line [49, 87, 283, 539, 708, 810, 922]
```

2026-12-21 49 → 2026-12-27 922（+873）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e62137e0c7e4` · [字段定义](../../DATASET.md)*
