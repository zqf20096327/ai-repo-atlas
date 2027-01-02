# Valen-Team/Valen-Skydive

⭐ 941 · JavaScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Valen-Team/Valen-Skydive) · [官网](https://valen-team.github.io/valen-skydive/) · 组织维护 · 中文 README

**跨平台开源 AI 桌面助手：语音/文字操控桌面并逐步审批**

受 OpenAI Skydive 启发的开源桌面助手，以悬浮栏接收语音或文字任务，通过 OCR 与虚拟指针操作桌面应用，支持 Guide Only 高亮提示、逐步点击审批与 Esc 随时接管。需配置视觉模型：可复用已登录 CLI、接入云 API 或用 Ollama/LM Studio 本地运行；语音识别本地执行，支持中英文。提供 macOS（公证）、Windows x64、Linux（X11/Wayland）安装包，Apache 2.0 许可，另含独立 MCP server。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 悬浮栏语音/文字输入任务，本地中英文语音识别
- 三种控制模式：Guide Only 高亮、逐步审批、Esc 随时接管
- 视觉模型可本地运行（Ollama/LM Studio）或接入云 API
- 附 Standalone MCP server 供编码 agent 调用屏幕捕获

## 适用场景

- 在 Chrome 中让助手对比供应商报价并填表
- 让助手圈出按钮并指导自己完成操作
- 用 Esc 中断助手改写任务方向（如改为保存草稿）

## 场景标签

`GUI 自动化` `AI 助手` `语音识别` `OCR` · 领域:效率与自动化

## 证据(README 行号)

> L3:  The interruptible open-source AI desktop assistant · macOS, Windows &amp; Linux
> L29: |**Bring your own vision model**|Run fully locally with Ollama or LM Studio, reuse a signed-in CLI, or connect your
> L30: |**Local voice + text**|Built-in local Mandarin and English speech recognition, or skip microphone access and type.

## 星数曲线

```mermaid
xychart-beta
    title "Valen-Team/Valen-Skydive 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 905 --> 907
    line [906, 906]
```

2027-01-01 906 → 2027-01-02 906（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e7820a3f4fb7` · [字段定义](../../DATASET.md)*
