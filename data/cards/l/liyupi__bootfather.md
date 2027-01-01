# liyupi/bootfather

⭐ 6 · Java · MIT · 推送 2026-12-28 · [GitHub](https://github.com/liyupi/bootfather) · [官网](https://bootfather.com) · 组织维护 · 中文 README

**面向 Java 企业研发团队的企业级后台脚手架与 AI 应用开发底座**

基于 JDK 21、Spring Boot 4.2、Spring AI、Spring AI Alibaba、MyBatis-Plus、Sa-Token 与 Vue 3.5 构建的 Java 快速开发平台，由 15 个 Maven 模块组成，含 5 个可热开关或物理移除的可逆插件。AI 侧提供多模型主备容灾与脱敏网关、权限感知 RAG 知识库、受控 MCP 工具中枢、Agent Graph 断点审批工作流、ChatBI 安全问数，以及 Dify/RAGFlow/百炼外部智能体纳管桥接。核心底座与十二篇文档按 MIT 开源，另有九套付费行业模板；默认关闭外部遥测，提供离线模拟模型通道与演示账号。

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

- 多模型主备容灾网关统一接入 DeepSeek、通义千问、豆包、Kimi 与内网 Ollama，含脱敏与配额审计
- 权限感知 RAG：数据库检索前按租户、部门、角色过滤文档切片
- 唯一 AI 防腐层：仅一个适配器模块依赖 Spring AI，ArchUnit 门禁阻断越界导入
- npx bootfather 命令行交互式生成二次开发工程，模块发布于 Maven Central

## 适用场景

- 搭建带多租户 RBAC 与支付审批的企业后台并接入大模型能力
- 建设按部门权限隔离的私有知识库问答系统
- 通过自然语言问数生成只读 SQL 图表（ChatBI）
- 将已有 Dify/RAGFlow 工作流纳入权限与审计体系统一管理

## 场景标签

`工作流自动化` `文档问答` `RAG` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L29: BootFather 是由程序员鱼皮与上海鱼鸢网络技术有限公司团队原创打造的开源企业级 Java 快速开发平台、后台脚手架与 AI 应用开发底座。整个项目的后端基于 JDK 21 虚拟线程、Spring Boot 4.2、Spri
> L76: |核心底座|`bootfather-core-ai`|定义不依赖 Spring AI 的纯净领域契约，实现多模型主备路由、四层安全护栏、权限感知 RAG、受控 MCP 与断点状态管理|核心必选|

## 星数曲线

```mermaid
xychart-beta
    title "liyupi/bootfather 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-12-24 4 → 2027-01-01 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `09f146dbbea1` · [字段定义](../../DATASET.md)*
