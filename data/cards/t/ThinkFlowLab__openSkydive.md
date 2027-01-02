# ThinkFlowLab/openSkydive

⭐ 572 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/ThinkFlowLab/openSkydive) · [官网](https://thinkflowlab.ai/openskydive/) · 组织维护 · 中文 README

**开源桌面 Agent：语音/文本/MCP 驱动电脑操作，可接任意模型**

面向 macOS、Windows 与 Linux 的免费桌面代理应用：用户说出或输入任务，代理代替用户在应用程序中点击与输入。支持云端模型与本地模型（Ollama、LM Studio），Claude Code、Codex、Cursor 等 MCP 客户端也可驱动它。内置 Demo 模式可在无模型调用下预演脚本步骤；提供 --doctor 设置自检命令、SHA256 下载校验、自动更新与三平台安装包（DMG/EXE/DEB）。限制：Mac 构建未经 Apple 公证、Windows 安装器未签名；Linux 仅支持 X11 会话；语音预览功能在部分平台可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持云模型与本地模型（Ollama/LM Studio，可运行在另一台机器）
- MCP server 模式，Claude Code/Codex/Cursor 等 MCP 客户端可驱动
- 一次模型调用执行多步操作，区别于逐步截图的 computer-use 流程
- 三平台安装包与 --doctor 自检命令、SHA256 校验

## 适用场景

- 用语音或文字让代理替我操作桌面应用完成任务
- 用本地运行的模型控制电脑，避免屏幕内容上云
- 把 Claude Code 等 MCP 客户端接入桌面自动化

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `daf325102573` · [字段定义](../../DATASET.md)*
