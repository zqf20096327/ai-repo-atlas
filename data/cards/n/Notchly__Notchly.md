# Notchly/Notchly

⭐ 65 · Swift · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Notchly/Notchly) · [官网](https://notchly.xyz) · 个人维护 · 中文 README

**macOS 刘海坞工具：音乐/文件/会议控制与编码 agent 任务跟踪**

基于 mac 刘海区域的状态工具，功能覆盖音乐播放控制、文件暂存架、剪贴板历史、计时器/番茄钟、日历会议一键加入、外接显示器适配等。AI 相关部分：通过本地 hook 安装跟踪 Codex、Claude Code、Cursor 的任务状态并显示计时与结果通知，Grok Bot 走桌面横幅检测；可选 AI Translator 需单独下载 1.35 GB Tencent Hy-MT3 模型，在 Apple silicon 上离线翻译 17 种语言。以签名 DMG 分发，要求 macOS 14.6+，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过本地 hook 跟踪 Codex/Claude Code/Cursor 会话的运行状态与计时
- hook 仅记录状态标识符，排除提示词、响应与工具参数
- 可选本地翻译模型（Tencent Hy-MT3，Apple silicon + Metal，离线可用）
- DMG 签名公证分发，兼容无刘海显示器

## 适用场景

- 在刘海区查看编码 agent 的任务进度并跳回终端
- 管理剪贴板历史与常用文件拖拽
- 离线翻译选中文本并回贴

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Control music, drop files, join meetings, and follow coding tasks from your Mac’s notch.
> L81: Open **Settings → Extensions → AI Translator** and choose **Install**. The optional 1.35 GB Tencent Hy-MT3 model ru
> L103: Open **Settings → AI Agents** and install a hook for each coding agent you use. Grok Bot uses desktop banners inst

## 星数曲线

```mermaid
xychart-beta
    title "Notchly/Notchly 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-16", "2026-12-18", "2026-12-26", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 58 --> 66
    line [59, 60, 61, 62, 63, 64, 65, 65]
```

2026-12-03 59 → 2027-01-02 65（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `87ecc0d9697f` · [字段定义](../../DATASET.md)*
