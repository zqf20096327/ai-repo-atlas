# ngofatou/swarm-openai

⭐ 44 · Rust · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/ngofatou/swarm-openai) · [官网](https://ngofatou.github.io/swarm-openai/) · 组织维护

**Python 多智能体编排框架：代理交接、共享内存与并行路由**

面向 Python LLM 工作流开发者的多智能体编排框架，提供代理间任务交接（handoff graph）、共享内存存储与并行任务路由。README 以 Windows 10/11 用户访谈形式呈现典型工作流：先定义代理清单与路由函数，再写入提示词；支持内存快照固定到运行记录、导出交接轨迹用于调试与交接。提供 Windows 安装向导与在线参考页面，MIT 许可，由社区贡献者维护，与 OpenAI 无隶属关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 代理交接图（handoff graph）管理多智能体任务流转
- 共享内存存储支持 schema 预定义与快照固定
- 并行任务路由，支持最大交接深度（hop count）配置
- 提供 Windows 10/11 安装向导与在线参考页

## 适用场景

- 在客户端项目间路由工单至专业代理
- 调试多智能体交接图中的路由条件
- 通过内存快照与交接轨迹向后续工程师交接工作

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Swarm Openai - agent handoffs, shared memory, parallel routing, Python LLM workflows
> L19: A backend engineer at a small automation studio, writing Python LLM workflows for clients for about eighteen months
> L60: Swarm Openai is an open source framework maintained by its contributors. OpenAI is a trademark of OpenAI, L.L.C. Th


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `9ecfee4771b4` · [字段定义](../../DATASET.md)*
