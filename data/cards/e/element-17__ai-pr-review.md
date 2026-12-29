# element-17/ai-pr-review

⭐ 3 · Java · 推送 2026-12-25 · [GitHub](https://github.com/element-17/ai-pr-review) · 个人维护 · 中文 README

**开发者用的 GitHub PR 智能代码评审平台**

全栈式 GitHub Pull Request 智能评审平台：输入公开 PR 链接，系统异步生成分层变更总结、重点文件排序、7 类风险缺陷识别，并经行号与证据强校验丢弃无法定位的问题。采用两阶段 Tool-Calling Agent，第二阶段通过只读工具补充跨文件上下文，且隔离注释中的 Prompt 注入。前端为 React 19 + TypeScript 交互式 Diff 工作台，后端为 Spring Boot 4 + MySQL + Redis，含账号权限、多模型管理与并发容错。安装需 Java 17 构建 jar 并配合 npm 启动前端，也提供 Docker Compose 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两阶段 Agent 评审：分层总结 + 只读跨文件工具循环（read_file/find_callers/read_tests）
- 行级防幻觉校验：文件归属、新增行号命中与证据完整度强校验，问题自动丢弃或降级
- 无 Key 本地联调：pr.ai.provider=fake 确定性模拟引擎 + Playwright 端到端套件
- 内置 fake 供应商与确定性模拟引擎，无模型 Key 亦可跑通全链路（L52、L75）

## 适用场景

- 输入公开 PR 链接自动生成评审报告并定位到具体代码行
- 团队对大 PR 做风险缺陷识别与重点文件排序
- 对 AI 评审结果做人工确认与反馈闭环，导出 Markdown 报告

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L39: **AI PR Review** 是一个全栈式 GitHub Pull Request 智能评审平台。输入任意公开 PR 链接，系统异步完成**分层变更总结、重点文件排序、跨文件只读上下文检索、7 类风险缺陷识别与代码行号/证据强
> L51: - **账号、权限与多模型治理**：集成 Sa-Token + Redis 双 Token（Refresh 旋转）、BCrypt、GitHub OAuth 登录与用户级 Token 绑定；支持管理员配置 OpenAI 兼容 / A
> L58:     FE["前端 · React 19 + TypeScript<br/>工作台 / 虚拟滚动 Diff / 版本对比 / ECharts 看板"] -->|REST /api/*| API["Spring Boot 4.0 

## 星数曲线

```mermaid
xychart-beta
    title "element-17/ai-pr-review 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `1b96ad500f42` · [字段定义](../../DATASET.md)*
