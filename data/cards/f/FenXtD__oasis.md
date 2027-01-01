# FenXtD/oasis

⭐ 11 · JavaScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/FenXtD/oasis) · 个人维护

**模型无关的开源 agent 平台与运行时，覆盖软件/研究/自动化**

OASIS 是一个开源 agent 平台与运行时，可接入托管或本地模型，为其提供规划、工具、协作 agent 子网络与完成前校验机制：验证门检查测试是否真实通过、页面是否真实打开、数字是否来自代码输出。支持终端、Web、桌面三种界面，全部自托管在用户自己的机器或服务器上，无需托管服务。提供权限模式、命令风险分析、秘密脱敏与 Docker/bubblewrap 沙箱；支持 MCP/A2A 协议、48 个内置应用连接器与 8 个聊天应用网关。需 Node.js ≥ 22.19，提供 curl 脚本、PowerShell、Homebrew、源码与桌面安装包多种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 验证门机制：引用未打开的页面、未通过的测试会被标记
- 多 agent 协作：子 agent 与团队网络，带调度器、共享预算与知识板
- 支持 MCP 与 A2A 协议，48 个内置应用连接器，8 个聊天应用网关
- 终端/Web/桌面多界面，兼容 Claude Code 配置，Codex/Gemini CLI 插件转换加载

## 适用场景

- 让 agent 修代码并真实运行测试验证修复
- 做带来源核验的深度研究并生成引用报告
- 定时执行例行任务并通过 Telegram/Slack 等聊天应用交互
- 驱动浏览器与屏幕完成自动化操作

## 场景标签

`多智能体` `浏览器自动化` `GUI 自动化` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L8:  OASIS is an open-source agent platform and runtime.
> L9:  Connect any model, hosted or local, and OASIS gives it the planning, tools, collaborating agents and checks
> L52:  OASIS in numbers: more than 4,500 tests in the suite, 48 built-in app connectors, 8 chat app gateways, and 0 hoste

## 星数曲线

```mermaid
xychart-beta
    title "FenXtD/oasis 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 10 --> 13
    line [12, 11, 11]
```

2026-12-25 12 → 2027-01-01 11（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `996f684ffb0c` · [字段定义](../../DATASET.md)*
