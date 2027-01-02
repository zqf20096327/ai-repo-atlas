# El-12stu/RelaMind

⭐ 214 · Java · MIT · 推送 2027-01-01 · [GitHub](https://github.com/El-12stu/RelaMind) · 个人维护 · 中文 README

**单用户本地体验的个人日记 AI 回顾与成长分析应用**

面向个人记录与回顾的 AI 应用原型：智能对话（含日记 RAG 检索与模式路由）、成长日记（7/30/90 天统计与带来源的 AI 观察）、创作模块（资料多轮回顾与用户确认分镜后生成约 10 秒 720p 静音短片）。后端 Java 21 单体部署，采用 Spring AI、ReactAgent 工具循环与 StateGraph checkpoint，向量索引可重建；仅支持单用户部署，无登录认证。提供本地 mvnw/npm 启动与 Docker Compose（GHCR 镜像）两种运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 日记 RAG 检索与索引 outbox 同步机制，索引失败可保留待处理项
- ReactAgent 个人资料回顾任务：只读工具、证据校验、可续读 SSE 事件
- 短片分镜生成后 StateGraph 暂停，需用户确认同一分镜版本才恢复
- 模型出口遮盖手机号、邮箱、身份证号、卡号及配置姓名

## 适用场景

- 本地记录日记并获得带来源的周期性回顾分析
- 导入个人资料进行多轮 AI 回顾
- 选取日记与资料生成回忆短片

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L9: RelaMind 是一个面向个人记录与回顾的 AI 应用原型。它结合日记、可重建的向量检索、带来源的个人资料分析和用户确认式短片任务。项目当前适合单用户本地体验与技术验证，尚无登录认证，不能作为公开的多用户日记服务。
> L144: |Spring AI|Spring AI 2.1.1|`ChatClient`、Advisor、JDBC Session、RAG、Embedding、PgVector|
> L145: |Agent 编排|Spring AI Alibaba Agent Framework 2.1.0.1|`ReactAgent` 工具循环、结构化输出、`StateGraph` 检查点和暂停恢复|

## 星数曲线

```mermaid
xychart-beta
    title "El-12stu/RelaMind 星数(近 4 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-12-03", "2027-01-02"]
    y-axis "stars" 211 --> 215
    line [212, 213, 214, 214]
```

2026-11-17 212 → 2027-01-02 214（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `2900faf93bfd` · [字段定义](../../DATASET.md)*
