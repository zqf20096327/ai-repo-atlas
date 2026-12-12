# microsoft/multi-modal-customer-service-agent

⭐ 79 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/microsoft/multi-modal-customer-service-agent) · 组织维护

**基于 Azure 的多模态实时客服 agent 解决方案加速器**

以旅行客服助手（航班/酒店）为场景的参考架构演示：浏览器 WebRTC 全双工语音加 Sideband WebSocket 实现实时打断与注入，单一通道评估模型做域路由、紧急度分诊、提示注入与图像分诊门控；Responses API 域 worker 绑定经服务端验证的认证上下文执行工具；预订变更经带外确认卡在单条 SQL 事务中原子提交。面向需要搭建实时多模态客服系统的开发者与工程师，需配置 Microsoft Foundry、Azure Managed Redis 与 Entra ID，可用 azd 部署到 Azure。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WebRTC 全双工语音，支持句中打断与 <=400 token 注入
- 单通道评估（约 128 ms、0 输出 token）完成路由、分诊与安全门控
- 工具调用严格绑定不可变的服务端认证上下文
- 预订变更经带外确认并以幂等键保护的单事务提交

## 适用场景

- 搭建需要实时语音交互的多域客服系统
- 为客服 agent 添加带确认屏障的安全预订变更流程
- 参考该架构做身份验证、会话存储与可观测性的生产化设计

## 场景标签

`语音 Agent` `多模态` · 领域:对话与助手

## 证据(README 行号)

> L5: This repository demonstrates a production-hardened, real-time multi-modal & multi-domain customer service architectu
> L14: The solution centers on a travel customer service assistant (flights and hotels) that helps authenticated customers

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/multi-modal-customer-service-agent 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 78 --> 80
    line [79, 79]
```

2026-11-13 79 → 2026-12-12 79（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `02c80367872a` · [字段定义](../../DATASET.md)*
