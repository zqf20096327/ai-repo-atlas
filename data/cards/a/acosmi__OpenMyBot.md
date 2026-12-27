# acosmi/OpenMyBot

⭐ 20 · Rust · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/acosmi/OpenMyBot) · [官网](https://wrokbot.com) · 组织维护 · 中文 README

**本地优先的 AI agent 平台：调度任务并审核代理请求**

以 Rust 编写、本地优先运行的 AI agent 平台，将用户电脑上已运行的 agent 连接到 CLI 与 MCP 插件；支持定时任务（工作日晨报）、通知免打扰时段，以及在批准权限请求前审核 agent 拟执行的操作。共享引擎支持 agent 协作、浏览器交互与计算机控制。项目处于开发阶段，macOS 首发验证进行中，部分驱动（DeepSeek Harness、Google Antigravity）尚未通过版本验收而处于阻止启动状态。数据存储依赖本地 PostgreSQL 17。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 daemon 管理 CLI、MCP 接口与任务运行历史
- 定时任务调度与权限请求的审核/批准机制
- 共享 Rust 引擎同时驱动 OpenMyBot 与 Wrok Bot（桌面/服务器/移动端）
- MCP 凭据吊销恢复流程与代理 TLS 部署配置

## 适用场景

- 在本地电脑上调度 AI agent 执行定时任务
- 在批准前审核 agent 想执行的操作
- 通过 MCP 插件接入已有 agent 工作流

## 场景标签

`多智能体` `浏览器自动化` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L22: OpenMyBot connects the agents you already run on your computer to a CLI and an MCP plugin. You can schedule a weekd
> L36: Both products share a Rust engine. **OpenMyBot** provides a local daemon, CLI and MCP interface. **Wrok Bot** provi

## 星数曲线

```mermaid
xychart-beta
    title "acosmi/OpenMyBot 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-07", "2026-12-12", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 12 --> 21
    line [13, 16, 17, 18, 19, 20, 20]
```

2026-11-28 13 → 2026-12-27 20（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0c568f9c8bd5` · [字段定义](../../DATASET.md)*
