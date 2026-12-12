# ITC-cloud-soft/biz-ai

⭐ 3 · JavaScript · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/ITC-cloud-soft/biz-ai) · [官网](https://biz-ai.myaiportal.net) · 组织维护 · 中文 README

**让企业业务系统主动说话的 DeepSeek Harness 插件集**

一组运行在 DeepSeek Harness（DSH）agent 运行时上的插件：业务系统通过 Bridge v1（HTTP 协议）和一个 YAML manifest 描述角色、事件、AI 可调用的工具与剧本，agent 据此以每位员工自身权限读取数据、只通知相关人、在聊天（Slack/LINE/飞书/Teams 等）中发起审批卡片，人的批准回写业务系统。manifest 未声明的能力 AI 不可执行，部署前有校验器，桥接实现有 52 项一致性检查。需单独安装 DSH 运行时（首次下载约 900 MB），Node 22.19+ 与 pnpm 10。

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

- YAML manifest 声明 AI 权限边界，未声明即不可执行，校验器在部署前拦截
- 以员工本人的短期委托令牌（delegation）读取数据，AI 只能提案，批准由人在聊天中完成并由代码强制
- Bridge v1 协议 + 52 项一致性检查，业务系统加一个小桥即可接入，无需重写业务逻辑
- 对话模型可在 DSH 上配置为 OpenAI、Azure OpenAI、Anthropic、DeepSeek 或任意 OpenAI 兼容网关

## 适用场景

- 采购申请超时自动提醒审批人并在聊天中一键批准
- IT 服务台/巡检/库存/考勤等系统让 agent 按员工权限查询与跟进
- 用配套 skill 让 AI 编码代理完成业务系统的接入评估与实施

## 场景标签

`AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L33: **What it is:** a set of plugins for DeepSeek Harness (DSH), DeepSeek's
> L52: - **Nothing extra to run.** The agent, the models and the chat connections come from DSH and its plugins. Biz AI ad
> L59: Agent builders such as LangChain or Dify help you build a new agent and its tools. Biz AI starts from the systems y

## 星数曲线

```mermaid
xychart-beta
    title "ITC-cloud-soft/biz-ai 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `7667433d9f1e` · [字段定义](../../DATASET.md)*
