# fursonek/wingmode

⭐ 94 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/fursonek/wingmode) · [官网](https://fursonek.github.io/wingmode/) · 个人维护

**Windows 桌面语音/视觉 computer-use agent，本地优先**

用 Rust 编写的开源 Windows 桌面 agent：用户说一句话，它读取屏幕、操作鼠标键盘完成任务，永久性操作（发送、支付、删除、命令）需用户物理按键确认，且确认规则为代码实现而非模型约束。语音识别与合成在本机运行（可选下载 466 MB Parakeet 模型）。模型可自选：Claude、OpenAI、Gemini、OpenRouter 或本地服务器（Ollama/LM Studio 等），密钥存于 Windows Credential Manager，无账号无遥测。安装包免管理员权限，也支持源码构建（需 Visual Studio Build Tools）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 危险操作需真实设备物理确认，规则以代码实现
- 支持 Claude/OpenAI/Gemini/OpenRouter 及本地 OpenAI 兼容服务器
- 语音识别与合成在本机运行，无遥测
- MCP 服务器与客户端双向支持，可接入 claude-code/cursor 等其他 agent

## 适用场景

- 用语音指挥 PC 完成重命名截图、起草邮件等桌面任务
- 本地模型环境下无外流的桌面自动化
- 把屏幕视觉与操作能力借给已有的 coding agent

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Say what to do, and Wingmode does it on your PC.
> L14: Wingmode is a free, open-source agent for the Windows desktop, and an open alternative to OpenAI
> L18: You say "Send Ana the March report". Wingmode's cursor drags the file into a new email and fills it in, then stops 

## 星数曲线

```mermaid
xychart-beta
    title "fursonek/wingmode 星数(近 8 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 102
    line [11, 33, 51, 61, 85, 89, 94, 94]
```

2026-12-25 11 → 2027-01-02 94（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `2492e7d41ae5` · [字段定义](../../DATASET.md)*
