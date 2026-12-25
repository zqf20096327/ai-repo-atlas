# guigulaoshi/catbox

⭐ 68 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/guigulaoshi/catbox) · 组织维护 · 中文 README

**本地 AI 工作台：同一聊天中切换多个 CLI agent 并自定义界面**

CatBox 是一个 MIT 许可的本地优先桌面应用，将 Antigravity、Claude Code、Codex 等 ACP agent 接入同一聊天界面，支持中途切换 agent 并自动生成交接上下文。每个聊天可生成专属 UI（行程页、视频时间线、打印预览等），桌面端同时作为服务器，可通过手机或浏览器访问，支持 Tailscale 配对与 Android 专用应用。用户可通过聊天让 agent 修改 CatBox 自身代码，修改先在 staging 副本测试。运行前提是至少安装并登录一个 CLI agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一聊天中切换 Antigravity/Claude Code/Codex 等 ACP agent，自动生成交接上下文
- 每个聊天可生成专属 UI，提供 TravelCat/CupCat/CatMoney 三个模板
- 桌面端即服务器，手机或浏览器可远程访问，支持 Tailscale 配对
- 通过聊天让 agent 修改 CatBox 自身，先在 staging 副本测试再切换

## 适用场景

- 在多个 CLI agent 间共享同一对话上下文，绕过单一 agent 的用量限制
- 通过聊天生成行程页、视频时间线等定制界面
- 从手机远程访问家里或公司电脑上的 AI 工作台

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L7: - **Switch agents anytime**: Antigravity, Claude Code, Codex or any ACP agent, right in the same chat. The new one p
> L11: Free and open source (MIT), no registration, works on macOS and Windows (Linux runs in the browser), and connects f

## 星数曲线

```mermaid
xychart-beta
    title "guigulaoshi/catbox 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 21 --> 72
    line [25, 59, 68]
```

2026-12-23 25 → 2026-12-25 68（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `686f03796f19` · [字段定义](../../DATASET.md)*
