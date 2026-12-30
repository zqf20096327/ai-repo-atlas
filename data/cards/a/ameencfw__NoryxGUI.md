# ameencfw/NoryxGUI

⭐ 12 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ameencfw/NoryxGUI) · [官网](https://www.amtixdev.xyz/NoryxGUI) · 个人维护

**OpenCode 编码引擎的桌面图形客户端，无需终端**

基于 Tauri 2 + React 的原生桌面应用，通过启动并连接本机真实的 OpenCode 服务器为用户提供聊天界面。功能包括引导式安装与配置向导、逐 token 流式输出、附件（图片/PDF/文本）、工具权限审批、项目与会话管理、多语言与主题切换。安装包约 2 MB，服务器仅绑定 127.0.0.1 且无遥测。目前仅提供 Windows 安装包，macOS/Linux 需从源码构建。自身不实现任何 AI。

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

- 引导式安装向导：自动查找或经 npm 校验 SHA-512 安装 OpenCode
- 流式聊天界面含 Markdown、代码高亮、模型思考与工具活动展示
- 工具权限审批与生成停止/重试/撤销文件更改
- Tauri 2 构建，安装包约 2 MB，本地优先无遥测

## 适用场景

- 不想用终端也能使用 OpenCode 编码引擎
- 图形化管理多个编码项目与会话历史
- 审批 AI 工具操作（文件编辑、命令执行）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: NoryxGUI is a native desktop client for OpenCode, the open-source AI coding engine. It doesn't
> L5:  A lightweight, beginner-friendly desktop app for OpenCode, with no terminal required.

## 星数曲线

```mermaid
xychart-beta
    title "ameencfw/NoryxGUI 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-14", "2026-12-27", "2026-12-30"]
    y-axis "stars" 6 --> 13
    line [7, 10, 11, 12, 12]
```

2026-12-09 7 → 2026-12-30 12（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `213bd47c0f6b` · [字段定义](../../DATASET.md)*
