# ThinkFlowLab/openSkydive

⭐ 587 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/ThinkFlowLab/openSkydive) · [官网](https://thinkflowlab.ai/openskydive/) · 组织维护

**开源桌面智能体：语音/文本/MCP 控制电脑操作**

免费的开源桌面 agent，覆盖 macOS、Windows 与 Linux。用户说出或输入任务后，agent 通过点击与输入操作本机应用完成目标。支持任意模型：云模型（默认 OpenRouter）、自建本地模型（Ollama/LM Studio）或无模型的 Demo 模式；Claude Code、Codex、Cursor 等 MCP 客户端可驱动它。提供三平台安装包，macOS 需授予辅助功能与屏幕录制权限，Linux 仅支持 X11 会话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音、文本或 MCP 三种方式下达桌面任务
- 任意模型可接入：OpenRouter/OpenAI 云模型或本地 Ollama/LM Studio
- macOS/Windows/Linux 三平台安装包，含 SHA256 校验与 --doctor 自检命令
- agent 可在单次模型调用中执行多个步骤

## 适用场景

- 用一句话让 agent 替我操作桌面应用完成任务
- 在本地用 Ollama 运行模型驱动桌面自动化
- 让 Claude Code 或 Cursor 通过 MCP 控制这台电脑

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **openSkydive is a free desktop agent for macOS, Windows and Linux.** Say or type a task, and an agent clicks
> L8: and types through your apps to do it. Use any model, including one that runs on your own computer with Ollama
> L9: or LM Studio. Claude Code, Codex, Cursor and other MCP clients can drive it too.

## 星数曲线

```mermaid
xychart-beta
    title "ThinkFlowLab/openSkydive 星数(近 16 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 628
    line [12, 91, 126, 142, 166, 214, 244, 277, 326, 370, 412, 437, 512, 536, 572, 572]
```

2026-12-17 12 → 2027-01-02 572（+560）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `c67723c165cc` · [字段定义](../../DATASET.md)*
