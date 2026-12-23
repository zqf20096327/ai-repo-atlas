# etherfunlab/eros-engine

⭐ 81 · Rust · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/etherfunlab/eros-engine) · [官网](https://eros.etherfun.xyz) · 组织维护 · 中文 README

**Rust 编写的 AI 陪伴引擎：持久记忆、关系状态与结构化用户洞察**

一个面向 AI 陪伴产品的有状态核心，提供双层记忆（稳定事实+关系叙事/日志）、六维随时间衰减的亲密度模型、角色决策引擎（规则+可选 LLM judge）、结构化用户画像与账本、SSE 流式聊天与语音打断通道、模拟世界/生活事件/约会/最多七人群聊。以四个 crate 拆分领域逻辑、模型访问、持久化与 HTTP 服务，可作 API 服务运行或嵌入 Rust 服务。服务器未发布到 crates.io，通过 Docker 镜像运行；官方 Web 客户端闭源，需自带 UI。AGPL-3.0，商业需另行授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双层记忆与周年回顾、六维亲密度衰减模型
- 语音打断（barge-in）专用低延迟通道，掉线轮次可重新生成
- BYOK/BYOC：终端用户自带端点与密钥、请求携带密封角色卡
- 全配置化世界模拟，未配置部署零查询零后台任务

## 适用场景

- 构建需要跨会话记住用户的关系型陪伴应用
- 为日记、教练、家教类产品提供有状态对话核心
- 让终端用户使用自己的聊天端点和 API key 运行角色对话

## 场景标签

`聊天机器人` `Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L31: This is not a generic agent framework. It is the stateful core for products where one persona gets to know the same
> L42: Four crates keep domain logic, model access, persistence, and the HTTP service separate. Run `eros-engine-server` a

## 星数曲线

```mermaid
xychart-beta
    title "etherfunlab/eros-engine 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-10", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 77 --> 82
    line [79, 78, 79, 80, 81, 81]
```

2026-11-24 79 → 2026-12-23 81（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `dc5d432428d2` · [字段定义](../../DATASET.md)*
