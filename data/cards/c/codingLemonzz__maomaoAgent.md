# codingLemonzz/maomaoAgent

⭐ 8 · Java · MIT · 推送 2026-12-28 · [GitHub](https://github.com/codingLemonzz/maomaoAgent) · 个人维护 · 中文 README

**给企业团队的多 Agent 权限隔离与治理工作台**

基于 RuoYi-Vue-Plus 6.x 与 DeepSeek Harness 协议理念构建的控制面+执行面分离平台：Java/Spring Boot 控制面复用组织架构与 Sa-Token 鉴权，对主脑/子 Agent、Skill、MCP 服务、模型密钥做统一纳管；Node.js 执行面网关支持多轮工具调用、子 Agent 委派、Docker 隔离沙箱与异步长任务轮询。提供 4 级资源可见范围、短期 JWT 执行期校验、A2A/HTTP_SSE/MCP 对外发布、Token 成本统计与会话审计。本地源码运行需 JDK 21、Node.js 22+、MySQL 8 与 Redis。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent/Skill/MCP/模型四类资产支持 ALL/DEPT/ROLE/PRIVATE 4 级授权与执行期 JWT 二次校验
- 一键将 Agent 发布为 A2A、HTTP_SSE、MCP 三种协议（独立 API Key、RPM 限流）
- Docker 沙箱双模式执行（非 root、只读根文件系统、CPU/内存/PID 限额）
- 按部门/用户/模型维度的 Token 成本统计与历史会话审计

## 适用场景

- 向内部员工开放 AI 工作台同时按部门控制可见的 Agent 与模型
- 复用已有 RuoYi-Vue-Plus 组织架构落地多 Agent 平台
- 通过 A2A/MCP 聚合内部旧系统并对外输出编排好的 Agent
- 审计各部门 Token 消耗与治理 Badcase 回答

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L16: **MaoMaoAgent** 专为**企业级用户与研发/业务团队**设计，解决 AI Agent 从「个人玩具 / 本地 CLI」走向「企业全员生产落地」时最核心的痛点——**权限隔离、资源管控、安全执行与成本审计**。
> L19: - **企业级控制面（Java / Spring Boot）**：基于成熟的开源企业级框架 **RuoYi-Vue-Plus 6.x** 构建，天然复用完善的组织架构（部门/岗位/角色/用户）、Sa-Token 认证鉴权、OSS 
> L20: - **自主编排执行面（Node.js / TypeScript）**：基于 **DeepSeek Harness (DSH)** 协议理念与自主编排模式构建企业级执行网关 `dsh-enterprise-gateway`，兼容 

## 星数曲线

```mermaid
xychart-beta
    title "codingLemonzz/maomaoAgent 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 7 --> 9
    line [8, 8]
```

2026-12-30 8 → 2026-12-31 8（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `17effc959a82` · [字段定义](../../DATASET.md)*
