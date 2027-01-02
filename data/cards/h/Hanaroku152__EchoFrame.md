# Hanaroku152/EchoFrame

⭐ 170 · Java · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Hanaroku152/EchoFrame) · 个人维护 · 中文 README

**面向视频创作者的开源 AI 工作台：用弹幕和评论定位问题、辅助回复**

提供评论与弹幕查询助手，生成观众反馈报告并标注时间点与原话，供创作者回到视频核对后再决定回复或修改片段；配套 Trace Studio 展示每次回答的执行链路、上下文构成与 Token 用量。Agent 侧提供意图/情绪三路识别、上下文压缩、长期记忆管理与执行预算机制。技术栈为 Java 17 + Spring Boot、Netty WebSocket 弹幕、RocketMQ 异步写入、MySQL/Redis/MinIO/Elasticsearch。JDK 17 + Maven 即可启动 Agent Demo，完整站点需配置 MySQL 与 Redis 等中间件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 观众反馈报告：聚类筛选弹幕/评论，标注原话与播放时间点
- Trace Studio 执行链路：上下文构成、首 Token 延迟与用量分析
- Agent 执行预算：工具失败次数、模型调用次数与总时长限制
- Netty + RocketMQ 弹幕广播与幂等异步写入

## 适用场景

- 从观众反馈报告回到视频定位值得修改的片段
- 本地运行 Agent Demo 学习工具调用与上下文工程
- 作为 Java 后端高并发场景的参考项目阅读架构图
- 在线体验预置问答并查看脱敏执行回放

## 场景标签

 · 领域:视频社区工具/AI 工作台

## 证据(README 行号)

> L3: 面向视频创作者的开源 AI 工作台。查阅评论与弹幕，回到视频核对观众原话，决定哪些问题值得回复、哪些片段值得改。
> L175: |服务端|Java 17、Spring Boot|业务接口、权限校验与 Agent 运行时|
> L183: 安装 JDK 17 和 Maven 3.6.3+，即可启动 Agent Demo，无需模型密钥或中间件。


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d02ee36164f2` · [字段定义](../../DATASET.md)*
