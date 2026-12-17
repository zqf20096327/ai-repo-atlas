# niuwoai/willdeep-cli

⭐ 252 · Rust · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/niuwoai/willdeep-cli) · [官网](https://willdeep.com) · 组织维护 · 中文 README

**自托管多智能体编码 CLI：常驻 Runtime 跑长任务编码代理**

Rust 编写的自托管 AI Coding Agent，客户端与 Runtime Daemon 分离，关掉终端/断 SSH/刷新浏览器任务继续执行。主控 Agent 协调、Worker 池分工，子 Agent 的验证命令由 Runtime 亲自执行、退出码裁决；每行改动归属到具体 Agent 与工具调用，支持 /rewind 回退与审计导出。经工作区策略、静态规则、AI 判官、OS 围栏、hooks 五道闸门审批写入操作。通过 OpenAI Chat Completions/Responses/Anthropic Messages 三种线格式接任意端点，支持 MCP 扩展与多机协作。Web 模式为单用户、无应用层鉴权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 终端 TUI/浏览器 Web/手机三端共享同一常驻 Runtime，任务跨客户端中断继续跑
- 每行改动可追溯到具体 Turn、Agent、工具调用，willdeep audit export 导出审计报告
- 子 Agent 验证以退出码为唯一裁决，测试块逐字比对防作弊
- 五道闸门：工作区策略/静态规则/AI 判官/OS 围栏（Seatbelt、bubblewrap）/hooks

## 适用场景

- 数据不出机房，用自有 GPU 跑开源权重执行编码任务
- 安全评审需要查证 Agent 到底改了什么、谁改的
- 长任务挂后台跑，通勤路上手机批审批
- 通过 MCP 连多台服务器组 Agent 集群协作

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L84: - Runtime 以服务化方式在后台运行
> L163: 四家主流竞品都是「一个进程里跑一个 Agent」。WillDeep 把 Runtime 做成常驻控制面，下面六件事都长在这上面：
> L218: - **自带模型，不锁厂商。** OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 三种线格式，加上 some.im 一键登录。Provider 身份和线格式

## 星数曲线

```mermaid
xychart-beta
    title "niuwoai/willdeep-cli 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-12-05", "2026-12-17"]
    y-axis "stars" 195 --> 272
    line [201, 263, 266, 262, 253, 252, 252]
```

2026-11-18 201 → 2026-12-17 252（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7644ac5961a9` · [字段定义](../../DATASET.md)*
