# Abhishek764/opensky

⭐ 64 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Abhishek764/opensky) · [官网](https://abhishek764.github.io/opensky/) · 个人维护

**开源桌面 AI 代理：用文字或语音指挥电脑完成屏幕操作**

受 OpenAI Skydive 启发的开源桌面代理，覆盖在桌面之上的操作层：按快捷键唤出命令栏，以文本或语音下达指令，代理读取屏幕截图后执行点击、拖拽、滚动、输入等动作，并可在透明浮层上圈注、指向和标注。通过 OpenAI 兼容 Chat Completions API 接入多种云端或本地视觉模型，敏感操作前需用户确认，鼠标移动或 Esc 即可中断。Windows 提供安装包，macOS/Linux 目前从源码运行。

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

- 文本与语音输入，屏幕截图驱动的点击/输入/滚动执行循环
- 支持 10 个模型提供方及任意 OpenAI 兼容服务器，含 Ollama/LM Studio 本地模型
- 敏感操作（发送/支付/删除等）等待确认，鼠标移动即时接管
- 透明浮层上的指向、圈注、箭头与标注显示

## 适用场景

- 用一句话让代理打开设置、回复邮件、整理选中内容
- 不想把屏幕截图发到云端时用本地模型执行桌面操作
- 用已有的 ChatGPT/Gemini 订阅账号驱动桌面代理而不另购 API key

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L6:  An open-source desktop agent that sees your screen, clicks, types, and draws on top of your apps.
> L29: Windows, macOS and Linux, and works with whichever model you choose:

## 星数曲线

```mermaid
xychart-beta
    title "Abhishek764/opensky 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 70
    line [3, 24, 64]
```

2026-12-16 3 → 2026-12-18 64（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `7cfadc81cab2` · [字段定义](../../DATASET.md)*
