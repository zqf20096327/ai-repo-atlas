# pungme/superagent-desktop

⭐ 41 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/pungme/superagent-desktop) · [官网](https://superagent.computer) · 组织维护

**给开发者统一运行多 AI 编码 agent 的 Mac 桌面客户端**

开源桌面应用，为已有 Claude Code、Codex 或 Antigravity 订阅的开发者提供统一运行界面：Conductor 主聊天将任务拆分给多个 agent，每个 agent 在独立的 git 分支副本中工作；内置可操作的浏览器面板、iOS Simulator 串流、Mac 应用自动化控制；agent 状态分组展示，关键操作前等待用户确认；支持 iPhone/iPad 配对远程应答，端到端加密经中继转发。提供 brew/scoop 安装与安装包下载，MIT 许可，无需 API key。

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

- 一个 Conductor 聊天调度多个 agent，各自在独立 git 分支副本工作
- 内置真实浏览器面板与 iOS Simulator 串流，agent 可直接操作
- 无 API key，使用已有订阅并可在账户额度耗尽时切换
- iPhone/iPad 配对应用远程查看与应答，端到端加密

## 适用场景

- 并行管理多个编码 agent 任务而互不冲突
- 让 agent 操作浏览器完成登录状态下的表单流程
- 离开电脑时通过手机回答 agent 的提问

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L103: Everything runs locally on your Mac, on the agent subscription you already have
> L104: — Claude Code, Codex or Antigravity, switchable per chat. No middleman server, no API key, no

## 星数曲线

```mermaid
xychart-beta
    title "pungme/superagent-desktop 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-20", "2026-12-21"]
    y-axis "stars" 36 --> 42
    line [37, 38, 39, 40, 41, 41]
```

2026-11-22 37 → 2026-12-21 41（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `0f514dc378a2` · [字段定义](../../DATASET.md)*
