# DrivingGodJ/workbuddy-qq-agent-gateway

⭐ 27 · JavaScript · 推送 2026-12-22 · [GitHub](https://github.com/DrivingGodJ/workbuddy-qq-agent-gateway) · 个人维护 · 中文 README

**QQ 群聊/私聊中的 AI Agent 网关桌面应用**

围绕 WorkBuddy 的原生桌面应用（macOS SwiftUI / Windows WinUI 3），将 Agent 接入 QQ 群聊与私聊：按会话保留独立上下文，读取合并转发与图片，发送文字、文件与表情；支持订阅只读来源汇总通知、人格导入导出、按会话配置模型/思考强度/工具权限，以及 Skill 与 MCP 扩展管理。提供安装包与六步安装登录向导，内置 SnowLuma 镜像源，局域网网页面板可在手机查看会话状态。需登录 WorkBuddy 与机器人 QQ 账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按会话独立上下文处理群聊/私聊任务，可读合并转发与图片
- 按会话配置模型、思考强度与工具权限，可随时暂停回复或终止任务
- Skill 与 MCP 全局安装，按会话开放或屏蔽
- macOS SwiftUI 与 Windows WinUI 3 原生界面，含局域网手机面板

## 适用场景

- 让 Agent 在 QQ 群里接任务、处理文件并回复
- 把通知按收集窗口汇总后送进指定会话
- 接入 Home Assistant 与小爱音箱做智能家居播报
- 通过手机网页面板查看会话处理进度

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5:  用原生桌面应用管理 WorkBuddy，让它在 QQ 群聊和私聊里接话、处理文件、整理通知。
> L38: |**按需开放工具**|按会话为日历、提醒事项与智能家居授权。支持 Home Assistant、小爱音箱播报和 QQ 空间，具体能力取决于本机配置和 QQ 桥接。|

## 星数曲线

```mermaid
xychart-beta
    title "DrivingGodJ/workbuddy-qq-agent-gateway 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-24"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-11-25 26 → 2026-12-24 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `a3e3fb1b00c9` · [字段定义](../../DATASET.md)*
