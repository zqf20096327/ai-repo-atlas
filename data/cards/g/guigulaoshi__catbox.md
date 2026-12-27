# guigulaoshi/catbox

⭐ 103 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/guigulaoshi/catbox) · 个人维护 · 中文 README

**本地优先的 AI 工作台：同一聊天中切换多种 CLI agent**

桌面端 AI 工作台，可在同一聊天中随时切换 Antigravity、Claude Code、Codex 或任意 ACP agent，切换时自动生成 handoff 使后续 agent 接续上下文。每个聊天可长出专属 UI（行程页、时间轴编辑器、打印预览等），并展示 agent 动作、后台任务与配额余量。桌面应用同时作为本机服务器，可从手机或浏览器访问，支持 LAN/Tailscale 配对；聊天、模板、技能存于用户目录。需至少一个已登录的 CLI agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一聊天内切换 Antigravity/Claude Code/Codex 等 ACP agent，自动 handoff 接续上下文
- 每个聊天可生成专属 UI，agent 工作时界面实时刷新
- 桌面应用兼作本机服务器，手机/浏览器可远程访问，Android 有专用 APK
- 可在聊天中让 agent 修改 CatBox 自身代码，先在 staging 副本测试再切换

## 适用场景

- 在 Antigravity 用量达限后无缝切到 Claude Code 继续当前任务
- 从手机或异地浏览器访问家里/公司电脑上的 agent 会话
- 规划行程或剪辑视频时获得与聊天并排的专属操作界面

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L7: - **Switch agents anytime**: Antigravity, Claude Code, Codex or any ACP agent, right in the same chat. The new one p
> L30: Once installed, it's a regular desktop app (available for both Mac and Windows). Just open it and start using it. W

## 星数曲线

```mermaid
xychart-beta
    title "guigulaoshi/catbox 星数(近 5 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 19 --> 100
    line [25, 59, 68, 77, 94]
```

2026-12-23 25 → 2026-12-27 94（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4a04ecf90733` · [字段定义](../../DATASET.md)*
