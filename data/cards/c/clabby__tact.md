# clabby/tact

⭐ 107 · Rust · Apache-2.0 · 推送 2026-11-17 · [GitHub](https://github.com/clabby/tact) · 个人维护

**终端里的编码 agent TUI：在命令行与浏览器中驱动模型改代码**

基于 Nanocodex 构建的 Rust 终端编码 agent，默认运行 OpenAI GPT-6 模型，也可驱动 Anthropic Claude 模型；登录复用 Codex 的 ChatGPT 凭据或 API key。每个进程同时提供 Web 界面（含代码评审面板），经 Tailscale 或 SSH 隧道可远程访问。支持 agent 向子 agent 委派任务、跨会话长期记忆（本地 sqlite 或远程后端）、技能加载与 MCP 服务器调用。README 明确警告不做命令沙箱，agent 以当前用户权限读写文件与运行进程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 终端 TUI 与浏览器 Web 界面共享同一会话（含代码评审面板）
- 子 agent 委派与跨会话记忆（本地 sqlite，可接远程团队后端）
- 复用 Codex ChatGPT 登录凭据，也可走 OPENAI_API_KEY
- 安装脚本与二进制自带校验和/签名验证的 self-update

## 适用场景

- 在终端中让 agent 读取与修改代码仓库
- 手机/浏览器远程接入本机运行的编码会话
- 在评审面板中对分支 diff 做 AI 评审与提问
- 团队共享 agent 记忆（远程 memory 后端）

## 场景标签

`编码 Agent` `代码审查` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: Tact is a coding agent for your terminal, built on Nanocodex.
> L12: memory across sessions, load skills, and call MCP servers.

## 星数曲线

```mermaid
xychart-beta
    title "clabby/tact 星数(近 4 点)"
    x-axis ["2026-10-29", "2026-11-08", "2026-11-30", "2026-12-01"]
    y-axis "stars" 103 --> 108
    line [104, 106, 107, 107]
```

2026-10-29 104 → 2026-12-01 107（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `61002568c9c7` · [字段定义](../../DATASET.md)*
