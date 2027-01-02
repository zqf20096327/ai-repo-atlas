# dkh-bk/banana

⭐ 4 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/dkh-bk/banana) · 个人维护

**自托管的编码 agent 协作工作区，网页/手机管理会话**

自托管的编码 agent 工作区：以 Claude Code（经 Claude Agent SDK 驱动）为主 agent，可将其他 agent 作为后端或审查者接入同一聊天界面，支持会话在 agent 间交接、旁观后台运行、侧边提问与快聊。提供流式聊天、工具卡片、权限提示、Web 终端（node-pty）、文件浏览与编辑、git 历史查看；支持桌面与手机 PWA 安装、Web Push 通知与语音输入。要求 Node 20+ 与本机 Claude Code 登录，通过 passkey/TOTP 注册鉴权，默认仅绑定 127.0.0.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 UI 接入多 agent：ACP（Antigravity）、OpenCode Go 网关与 Claude Code 同界面运行
- 可调用另一 agent 只读审查 lead 的工作，或切换为 Full access
- Web 终端跨刷新存活，可一键接管仍在 CLI 中打开的会话
- 可安装 PWA，Web Push 通知轮次完成，支持语音输入

## 适用场景

- 在浏览器或手机上管理多个编码 agent 会话
- 让一个 agent 审查另一个 agent 产出的改动
- 远程接管终端里正在运行的 agent 任务

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10:  A self-hosted workspace for coding agents, with Claude Code as the lead. Bring in other agents as backends or revi
> L20: Your own Claude Code, with its settings, plugins, skills and MCP servers, driven through the Claude Agent SDK. Stre

## 星数曲线

```mermaid
xychart-beta
    title "dkh-bk/banana 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3b128404c7cc` · [字段定义](../../DATASET.md)*
