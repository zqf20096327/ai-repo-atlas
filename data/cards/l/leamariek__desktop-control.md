# leamariek/desktop-control

⭐ 15 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/leamariek/desktop-control) · 个人维护

**用 Claude/Codex/Grok 操控 Windows/Linux 桌面应用的开源工具**

按下 Ctrl+Space 说出需求，已在本机登录的 Claude Code、Codex 或 Grok 程序会在桌面应用中执行操作：打开文件、填写表格公式、撰写邮件回复等，墨滴动画标注操作位置。无需 API key、无服务器，直接复用用户已有的订阅计划；可口头指定 AI，支持语音输入（声音经 Codex 传至 OpenAI）、Esc 双击停止、请求追加。支持 Windows 10/11 与 X11 Linux，Wayland 不支持。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Ctrl+Space 唤起，自然语言驱动桌面应用操作
- 无 API key、无自建服务器，复用本机已登录的 AI CLI 程序
- 墨滴动画同时充当指针、光标、笔与标注
- 支持按名称指定 AI、语音输入与即时停止

## 适用场景

- 让 AI 在表格中查找数据并填入公式
- 口述让 AI 起草并输入邮件回复
- 在沙盒桌面环境中自动化测试 AI 桌面任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: Desktop Control. Say it once. Claude, Codex or Grok does it on your desktop.
> L12: It runs the Claude Code, Codex or Grok program already signed in on your computer. No API key, and no server of our
> L83: |**Not yet**|Wayland|

## 星数曲线

```mermaid
xychart-beta
    title "leamariek/desktop-control 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-21", "2026-12-27", "2026-12-28"]
    y-axis "stars" 11 --> 16
    line [12, 13, 14, 15]
```

2026-12-18 12 → 2026-12-28 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `16aea3511033` · [字段定义](../../DATASET.md)*
