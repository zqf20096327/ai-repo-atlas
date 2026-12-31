# luoz76070-art/MobiCodex

⭐ 17 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/luoz76070-art/MobiCodex) · [官网](https://github.com/luoz76070-art/MobiCodex/releases/latest) · 个人维护 · 中文 README

**手机端远程跟进与审批电脑上 coding agent 会话的 Android 应用**

由 Android App 与电脑网关组成的远程控制工具：手机通过自建 HTTPS Broker 与网关通信，查看、回复、审批 Codex 桌面端、Claude Code、Claude CLI、DeepSeek Harness、CC Desk 与 OpenCode 的会话，支持文字、图片与最长 10 分钟的语音输入，并提供事项交接、收件箱暂存与本地知识库问答。网关主动外连 Broker，电脑无需开放端口；配对信息短期有效。电脑端网关需从源码构建运行，语音与知识库检索依赖网关侧配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手机上审批、回答提问并继续桌面 coding agent 会话
- 网关主动连接自建 Broker，跨网络访问且不开放电脑端口
- 任务完成或待审批时推送通知，多台电脑可切换管理
- 新 Agent 实现 SessionAdapter 即可接入统一会话界面

## 适用场景

- Agent 长时间跑任务时在手机上处理审批与提问
- 离开电脑后继续跟进和推进代码会话
- 把链接和文字存入收件箱交给电脑上的脚本与 Agent 处理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: 在手机上跟进、回复、审批电脑上的 Codex、Claude Code、DeepSeek、CC Desk 和 OpenCode 会话。
> L20: Agent 一跑就是几十分钟，中间常常要你点一下审批、回答一个问题，或者看一眼结果再决定下一步。人不在电脑前，它就只能干等。MobiCodex 让这些事在手机上就能做完。
> L114: |`apps/relay`|Fastify：电脑网关、各 Agent 适配器、Codex Desktop IPC、Broker 与 Tunnel|

## 星数曲线

```mermaid
xychart-beta
    title "luoz76070-art/MobiCodex 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-18", "2026-12-23", "2026-12-31"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-12-01 15 → 2026-12-31 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `4305822493bc` · [字段定义](../../DATASET.md)*
