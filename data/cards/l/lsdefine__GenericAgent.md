# lsdefine/GenericAgent

⭐ 14,634 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/lsdefine/GenericAgent) · [官网](https://github.com/lsdefine/GenericAgent) · 个人维护 · 中文 README

**自进化本地自治 agent 框架：任务沉淀为技能，控制系统执行**

以约 3K 行种子代码、9 个原子工具和约 100 行 Agent Loop 构成的自主 agent 框架，通过 TMWebdriver 注入真实浏览器（保留登录态），控制本地计算机的浏览器、终端、文件系统、键鼠输入、屏幕视觉与 ADB 移动设备。每次完成新任务会将执行路径固化为可复用 Skill，形成个人技能树；配合 L0-L4 分层记忆系统，上下文窗口控制在 30K 以内。支持 Claude/Gemini/Kimi/MiniMax 等模型，需填入 API key；预置 SOP 为中文，SOP 在 Windows 上打磨，macOS/Linux 由 agent 自行适配。安装需 Python 3.11 或 3.12。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.9 天,年发版 6,67 位贡献者
- 涨星:近 1 天 **+5**(自 20261016 起算)
- 安装:pypi 包 `prompt_toolkit` 月下载无数据
- 平台:— · 协议:MCP

## 能力要点

- 任务执行路径自动固化为 Skill，形成个人技能树
- 9 个原子工具 + 约 100 行 Agent Loop 的极简架构
- TMWebdriver 注入真实浏览器并保留登录会话
- L0-L4 分层记忆系统，上下文窗口小于 30K

## 适用场景

- 让 agent 操作真实浏览器完成网页自动化任务（含验证码场景）
- 通过 ADB 驱动手机应用完成查账、批量发消息等操作
- 日常重复任务（新闻摘要、选股、发邮件）首次教会后一行调用
- 作为 IM 机器人接入 Telegram/Discord/飞书等平台

## 场景标签

`Agent 框架` `Agent 记忆` `浏览器自动化` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L25: **GenericAgent** is a minimal, self-evolving autonomous agent framework. Its core is just **~3K lines of code**. Th
> L44: |🔌 **High Compatibility**|Supports Claude / Gemini / Kimi / MiniMax and other major models. Cross-platform.|
> L210: The entire core loop is just **~100 lines of code** (`agent_loop.py`).

## 星数曲线

```mermaid
xychart-beta
    title "lsdefine/GenericAgent 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14493 --> 14644
    line [14505, 14508, 14514, 14512, 14515, 14530, 14550, 14556, 14558, 14562, 14566, 14573, 14572, 14581, 14582, 14588, 14592, 14600, 14603, 14605, 14608, 14610, 14613, 14631, 14632, 14632]
```

2026-12-03 14,505 → 2027-01-02 14,632（+127）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6dee40b11912` · [字段定义](../../DATASET.md)*
