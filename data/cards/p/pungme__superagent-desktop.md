# pungme/superagent-desktop

⭐ 41 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/pungme/superagent-desktop) · [官网](https://superagent.computer) · 组织维护

**运行 Claude Code/Codex 的 Mac/Windows 多 agent 桌面客户端**

开源桌面应用，在单一聊天界面中并行运行 Claude Code、Codex 与 Antigravity 等 AI 编码 agent，无需 API key，使用用户已有的订阅账号。核心机制为 Conductor：主聊天将任务拆分给多个 agent，各 agent 在独立的 git worktree 分支副本上工作；内置真实浏览器面板、iOS Simulator 流、Mac 应用操作能力，并配 iPhone/iPad 应用通过端到端加密 relay 远程应答。所有计算在本地运行，合并/发布等操作需用户确认。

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

- Conductor 单聊天调度多 agent，各 agent 在独立 git 分支副本工作
- 内置真实浏览器面板与 iOS Simulator，agent 可直接操作并可见过程
- 订阅账号额度用尽时在同一对话中切换到下一账号或其他 agent
- iPhone 应用经端到端加密 relay 远程查看与应答 agent 提问

## 适用场景

- 同时并行处理多个编码任务并集中监督进度
- 让 agent 操作已登录的网站完成填表等流程
- 外出时通过手机继续推进 Mac 上的 agent 工作流

## 场景标签

`多智能体` `编码 Agent` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L104: — Claude Code, Codex or Antigravity, switchable per chat. No middleman server, no API key, no
> L29: Say what you want in plain words: "Turn these receipts into one PDF." The Conductor splits it into jobs, gives each

## 星数曲线

```mermaid
xychart-beta
    title "pungme/superagent-desktop 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-20", "2026-12-26"]
    y-axis "stars" 38 --> 42
    line [39, 40, 41, 41]
```

2026-11-27 39 → 2026-12-26 41（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `9e90e404086f` · [字段定义](../../DATASET.md)*
