# croit/aiplane

⭐ 44 · Rust · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/croit/aiplane) · [官网](https://www.croit.io/solutions/aiplane) · 组织维护

**企业自托管 AI 工作台与模型网关，连接应用、用户与模型**

自托管的组织级 AI 平台，包含三部分：员工工作区（持久对话、文件与画布文档、语音/图像、个人记忆与技能）、多后端模型网关（上游池、健康检查与副本间重试、别名与按质量/成本自动路由、OpenAI 与 Anthropic 兼容 API、服务端工具执行）以及业务 agent（可视化构建、测试套件、网站组件/A2A 发布、审批收件箱、定时与 webhook 触发）。管理员侧提供 OIDC 登录、按组授权、token 配额、ISO 27001 等数据分级。要求外部 OIDC 身份提供方与 OpenAI 兼容模型服务，自身不含模型服务器与密码登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容与 Anthropic Messages API 的多后端模型网关，支持池化、健康检查与自动路由
- 服务端 agent 执行：构建器、可重复测试、审批收件箱、定时与 webhook 触发
- 通过 MCP 与技能接入外部工具，支持 Git/WebDAV/Google Drive 知识库检索
- OIDC 身份、按组权限、token 配额与 ISO 27001/TISAX/BSI/TLP 数据分级

## 适用场景

- 为组织统一接入托管与自托管模型并控制谁能用哪些模型
- 让员工在合规边界内使用 AI 对话与公司文档问答
- 把内部业务流程封装为可发布、可审批的 agent
- 为已有应用提供统一的模型 API 入口与配额管理

## 场景标签

`模型网关` `文档问答` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5: Put AI to work across your organization with one self-hosted platform. AIplane
> L38: - 🔀 **One model gateway across providers.** Connect hosted and self-hosted
> L47: - 🔌 **Familiar APIs for existing clients.** Connect OpenAI-compatible chat,

## 星数曲线

```mermaid
xychart-beta
    title "croit/aiplane 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-14", "2026-12-25", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 37 --> 45
    line [38, 40, 41, 42, 43, 44, 44]
```

2026-12-04 38 → 2027-01-02 44（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `becdba2070db` · [字段定义](../../DATASET.md)*
