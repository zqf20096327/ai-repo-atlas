# freezinlove/days-with-miku

⭐ 27 · TypeScript · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/freezinlove/days-with-miku) · 个人维护 · 中文 README

**以初音未来为主角的 Windows 3D AI 桌面伙伴与个人智能体**

基于 Electron 与 Three.js 的 Windows 桌面应用：Miku 生活在一个实时渲染、随昼夜变化的 3D 房间里，用户可与其聊天、听歌、开启专注模式，或把调研、编程等任务交给她。Agent 部分基于 Pi 构建，Miku 作为主 Agent 规划任务，多个子 Agent 在后台并行承担资料调研、文件处理、编程与测试；支持定时任务、Skill 和 MCP，可同时跟进多个项目，并具备长期记忆与双日记机制。提供 Windows 安装包，也可经 Node.js 24+ 与 Git 从源码启动；通过设置界面接入 OpenAI 兼容或 Anthropic 兼容的模型服务，数据保存在本机，但任务会以本机账户权限执行命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 主 Agent 规划、多个子 Agent 后台并行工作（调研/文件/编程/测试）
- Three.js 实时渲染的昼夜 3D 房间与专注模式
- 基于 Pi 构建，支持定时任务、Skill 和 MCP
- 长期记忆与可互相翻阅的双日记机制

## 适用场景

- 和 3D 角色聊天、听歌、开启番茄钟专注工作
- 把项目调研和编程任务交给多 Agent 执行
- 作为桌面个人助理管理多个项目并预览成果

## 场景标签

`多智能体` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Days with Miku** 是一款以初音未来为主角的 Windows 桌面应用。Miku 生活在一个随昼夜变化的 3D 房间里。你可以和她聊天、听歌、一起专注，也可以和她讨论项目，把调研和编程工作交给她。
> L19: ## 你的 Personal Agent
> L23: Miku 作为**主 Agent**，负责规划任务和核对结果。多个**子 Agent** 可以在后台并行工作，分别承担资料调研、文件处理、编程和测试。

## 星数曲线

```mermaid
xychart-beta
    title "freezinlove/days-with-miku 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-21"]
    y-axis "stars" 5 --> 29
    line [7, 27]
```

2026-12-20 7 → 2026-12-21 27（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `744c88a64f95` · [字段定义](../../DATASET.md)*
