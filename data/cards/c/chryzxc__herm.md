# chryzxc/herm

⭐ 74 · Swift · MIT · 推送 2027-01-01 · [GitHub](https://github.com/chryzxc/herm) · [官网](https://herm-desktop.vercel.app) · 个人维护

**管理 Hermes Agent 的原生 macOS 菜单栏客户端**

基于 SwiftUI 的开源 macOS 桌面客户端，通过菜单栏以语音或文本与 Hermes Agent 对话，刘海区（notch）显示代理待审批状态。支持连接多个本地/远程/SSH 网关、并排比较会话、查看 GitHub PR、调度周期任务、在聊天中构建含并行步骤与审批门的工作流，并提供 Office 场景监控、用量报表与文件预览。要求 macOS 14+，需先安装 Hermes Agent 作为后端。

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

- 刘海区（notch）显示代理审批请求、运行状态与结果预览
- 多网关连接（本地/远程/SSH/Cloud）与并排会话比较
- 聊天内构建工作流：模板、并行步骤、审批门与 Kanban 任务
- 语音/文本对话、快捷键（双击 ⌘、⌥ Space）与 Time Machine 会话对比

## 适用场景

- 在菜单栏随时用语音或文本与 Hermes Agent 对话
- 集中监控并审批多个本地与远程代理的工作
- 用工作流模板把多步骤代理任务编排为并行执行
- 在刘海区快速查看代理配额与待审会话

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: **Herm is an open-source desktop client for Hermes Agent on Mac.** Start a chat by voice or text from the menu bar, 
> L11: Built with SwiftUI, Herm gives you a native GUI for local and remote agents. Compare chats side by side, review Git
> L23: 1. On **macOS 14 or later**, install Hermes Agent and check that `hermes` runs in Terminal for a local setup.

## 星数曲线

```mermaid
xychart-beta
    title "chryzxc/herm 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-23", "2026-12-27", "2026-12-28", "2027-01-02"]
    y-axis "stars" 61 --> 73
    line [62, 64, 63, 64, 65, 70, 71, 72, 72]
```

2026-12-03 62 → 2027-01-02 72（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0509eb572f13` · [字段定义](../../DATASET.md)*
