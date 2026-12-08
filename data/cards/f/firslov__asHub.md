# firslov/asHub

⭐ 139 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/firslov/asHub) · 个人维护 · 中文 README

**面向开发者的桌面 Agent 工作台：会话、子代理与终端集中管理**

基于 agent-sh 构建的开源桌面工作区应用，将对话、模型、自定义子代理、PTY 终端与项目文件集中在同一界面。核心机制为 bridge-agnostic 的 HTTP+SSE 服务器，按会话派生并监督一个 bridge 进程；回复与进度先行展示，思考与工具输出收进可展开的 Work log；操作带权限确认与变更预览。支持 Codex 登录或自配 API 凭据（计费遵循提供方限制），提供会话存档、插件系统、后台运行与跨设备互连预览；远程存档为只读，移动端语音需兼容网关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- bridge-agnostic 架构：每会话一个 bridge 进程，按 BusEvent 与 submit/cancel/close 接口解耦
- 自定义子代理与 Python 工作流：隔离脚本调用已保存角色，无 shell/网络/工作区直接访问
- 权限确认、变更预览与会话级批准的可审查执行轨迹
- 桌面安装包内置运行时，无需单独安装 Node.js

## 适用场景

- 按项目组织多个 Agent 会话并追踪任务交付
- 给子代理定义专属角色并编排多轮工作流
- 通过移动端或另一台电脑继续已授权的会话
- 本地查看、恢复或删除已存档的对话历史

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L10: asHub is an open-source desktop workspace powered by agent-sh. Keep conversations, models, subagents, terminals and
> L160: `src/hub.ts` is the core: a **bridge-agnostic** HTTP + SSE server that spawns and supervises one
> L63: 2. Configure your provider and default model in the right panel, or use supported Codex sign-in

## 星数曲线

```mermaid
xychart-beta
    title "firslov/asHub 星数(近 2 点)"
    x-axis ["2026-11-08", "2026-12-08"]
    y-axis "stars" 138 --> 140
    line [139, 139]
```

2026-11-08 139 → 2026-12-08 139（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `9c209b98f6ac` · [字段定义](../../DATASET.md)*
