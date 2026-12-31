# oussama2210/skymit

⭐ 5 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/oussama2210/skymit) · 个人维护

**免费开源的 Windows 桌面 AI 自动化助手，替代 Skydive**

用 Rust 编写的 Windows 桌面自动化程序：用户说出任务，程序读取屏幕上控件的名字与位置、移动指针、点击输入，由用户已有的 AI（Codex、Gemini Live、Claude Code 等 MCP 客户端）驱动，每步动作经过 Rust 编写的安全门控，删除前询问，Ctrl+C 或移动鼠标即停止。无自有订阅与服务器，密钥存于 Windows 凭据管理器。提供 zip 解压、PowerShell 一行脚本、源码构建及由 AI agent 代为搭建四种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 读取 Windows UI Automation 控件名称而非仅像素，必要时辅以截图
- 每个动作经 Rust 安全门控，删除前询问，拒绝密码/卡号/管理员窗口
- 支持 Codex、Gemini Live、Claude Code 等 MCP 客户端，无自有订阅
- 逐行流式执行动作并校验结果，无服务器不收集数据

## 适用场景

- 用语音或文字让 AI 代我操作 Windows 上的应用
- 在已有 ChatGPT/Gemini 订阅下免额外付费做桌面自动化
- 让 AI 帮我在记事本、计算器、浏览器里完成具体任务

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Skymitt is a free, open-source helping hand for your Windows PC.
> L6:  Say what you want. It sees your screen, moves the pointer and does it, with the AI you already have.
> L165: |AI|Codex app server, Gemini Live API, Model Context Protocol|

## 星数曲线

```mermaid
xychart-beta
    title "oussama2210/skymit 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-27 3 → 2026-12-31 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ca3bcd81ccdd` · [字段定义](../../DATASET.md)*
