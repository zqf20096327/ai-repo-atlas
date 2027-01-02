# DrivingGodJ/workbuddy-qq-agent-gateway

⭐ 27 · JavaScript · 推送 2026-12-31 · [GitHub](https://github.com/DrivingGodJ/workbuddy-qq-agent-gateway) · 个人维护 · 中文 README

**把 WorkBuddy/CodeBuddy Agent 接入 QQ 群聊与私聊的网关**

桌面网关应用，将 WorkBuddy（macOS 工作台）与 CodeBuddy CLI/Agent SDK 接入 QQ 群聊和私聊，按会话选择模型与三档执行权限（只读、工作区写入、完全访问）。支持收发图片/文件、语音转写（QQ 转写失败回退本机识别）、合并转发读取、通知按时间窗口汇总派发到订阅会话、人格模板导入与按会话分配 Skill/MCP。提供 macOS（arm64.pkg）与 Windows（setup.exe）安装包，依赖经六步向导准备，容器运行于 Colima（macOS）或 WSL 2（Windows）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个会话单独选择模型与三档执行权限（只读/工作区写入/完全访问）
- 支持图片、文件、合并转发、语音转写与 QQ 原生表情
- 通知按时间窗口汇总并派发到订阅的群或私聊
- 局域网手机面板查看回复进度，npm run demo 提供模拟数据演示

## 适用场景

- 在 QQ 群里发图纸并让 Agent 生成印前检查清单
- 把课程群设为只读来源，将通知汇总后推送到私聊
- 按群聊分配不同工具范围和 MCP 扩展

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5:  在 QQ 群聊和私聊里使用 WorkBuddy，为每个会话单独选择模型和执行权限。
> L22: 可以把资料群设为只读，给协作群开放工作区写入。如果 CodeBuddy CLI 支持 `--resume-create-missing`，网关会在下轮尝试重建误删的会话。两版都无法还原已删除的聊天记录。
> L30: > **权限提醒**　“完全访问”允许 Agent 在本机执行命令和读写文件。AI 对管理员授权的判断可能出错，第三方 MCP 服务可以按自身权限执行操作。请只接入可信会话，并核对扩展来源。安全说明

## 星数曲线

```mermaid
xychart-beta
    title "DrivingGodJ/workbuddy-qq-agent-gateway 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-09", "2027-01-02"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-12-03 26 → 2027-01-02 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `3cdb3d7c0c64` · [字段定义](../../DATASET.md)*
