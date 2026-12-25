# gilberto-eng/altair-ai-assistant

⭐ 23 · Python · 推送 2026-11-05 · [GitHub](https://github.com/gilberto-eng/altair-ai-assistant) · 个人维护

**开源语音 AI 助手，提供自动化与工程工具**

以 Python 编写的模块化桌面 AI 助手，整合语音交互（远程 API 转录 + Piper/ElevenLabs TTS）、操作系统自动化（打开应用、执行本地命令、网页搜索、整理文件）、WhatsApp Web 消息/语音发送、FastAPI 远程控制接口，以及 CAD/3D 文件生成与科学计算（方程求解、积分、物理模拟）。语音转录仅依赖远程 API，无本地转录模型；LLM 与语音参数通过界面配置。提供 MSIX 打包基础与离线安装包（内嵌 Python 3.10.0 与全部 wheels）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音交互：麦克风采集，转录仅经远程 API，TTS 支持 Piper/ElevenLabs
- 系统自动化：打开应用、执行本地命令、网页搜索、文件整理
- 自然语言生成 CAD/3D 文件与科学计算（方程、积分、物理模拟）
- WhatsApp Web 自动化发送语音/消息/文件，FastAPI 远程控制

## 适用场景

- 用自然语言让助手生成齿轮等 3D 机械模型
- 通过手机远程控制电脑上的助手执行任务
- 用 WhatsApp 自动发送助手生成的语音消息
- 让助手做工程计算并整理本地文件

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: Altair é um assistente de inteligência artificial open-source que combina interação por voz, automação do computador
> L7: - Interacao por voz: captura pelo microfone e transcricao exclusivamente via API remota; respostas por TTS (Piper/El

## 星数曲线

```mermaid
xychart-beta
    title "gilberto-eng/altair-ai-assistant 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-05", "2026-12-15", "2026-12-24", "2026-12-25"]
    y-axis "stars" 17 --> 24
    line [18, 20, 21, 22, 23, 23]
```

2026-11-26 18 → 2026-12-25 23（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `683fb3265bba` · [字段定义](../../DATASET.md)*
