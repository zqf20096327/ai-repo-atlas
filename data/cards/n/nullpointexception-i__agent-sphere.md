# nullpointexception-i/agent-sphere

⭐ 81 · Java · MIT · 推送 2026-12-24 · [GitHub](https://github.com/nullpointexception-i/agent-sphere) · [官网](https://as.buukle.top) · 个人维护 · 中文 README

**企业 AI Agent 托管平台：配置实例即可运行对话与任务**

以 Java/Spring Boot 构建的 Agent 托管平台，将 LLM、工具、浏览器操作、记忆与模型路由封装为可配置的 Agent 实例，提供对话、任务提交回调、一次性能力调用、数字员工（Super Agent）与桌面客户端五种交付形态。面向平台管理员、运营开发者、终端用户与外部业务系统。关键机制包括 ReAct 循环执行、多供应商故障切换、MCP 工具接入、设备级工具审批与 Redisson 多副本协调。不提供模型训练/微调，无 SaaS 计费模块，定时任务未上线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实例级配置、能力供给与模型路由三者解耦的托管架构
- 多 Provider 策略路由与回退实现模型容错
- MCP（Streamable HTTP）协议接入外部工具与 Chrome 扩展真实浏览器操作
- 设备双层审批与命令白名单控制本地工具执行

## 适用场景

- 业务团队不写代码配置一个能查资料、调 API、操作网页的 Agent
- 通过 IM/webhook 渠道把消息路由给数字员工并回执
- 外部业务系统以任务提交+回调方式消费 Agent 能力
- 桌面端授权后在用户本机执行 shell/桌面/媒体工具

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L23: > Package LLM + tools + browser + memory + model routing into a **configurable Agent instance**, and expose it thro
> L191: |Outbound|LLM providers|OpenAI-compatible streaming + vendor strategy|

## 星数曲线

```mermaid
xychart-beta
    title "nullpointexception-i/agent-sphere 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 75 --> 82
    line [78, 76, 79, 80, 81, 81]
```

2026-11-25 78 → 2026-12-24 81（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `9f43713e00c4` · [字段定义](../../DATASET.md)*
