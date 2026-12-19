# etherfunlab/eros-engine

⭐ 80 · Rust · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/etherfunlab/eros-engine) · [官网](https://eros.etherfun.xyz) · 组织维护 · 中文 README

**给开发者构建 AI 陪伴产品的有状态 Rust 引擎**

用 Rust 编写的 AI 陪伴引擎核心，拆分为 core/store/llm 四个 crate，可作为 HTTP 服务运行或嵌入自有 Rust 服务。提供两层记忆、六维关系亲密度演化、人格决策引擎、结构化用户画像、SSE 流式与语音打断通道、群聊、约会与模拟世界等机制。明确声明不是通用 agent 框架，而是供陪伴、日志、教练、导师类产品集成的有状态核心；官方 Web 客户端闭源，需自带 UI。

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

- 两层记忆与周年回溯：稳定事实、关系弧线、日期化情节与日志
- 六维关系亲密度按分级衰减写入，影响语气、深度与是否回应
- 完整聊天路径：SSE 流式、图像理解与生成、按任务选模型与回退
- BYOK/BYOC：终端用户自带聊天端点与密钥，或按请求传入密封角色卡

## 适用场景

- 为 AI 陪伴类产品提供跨会话的记忆与关系状态后端
- 构建需要人格一致性的角色聊天或教练/导师应用
- 部署支持语音打断与群聊的多角色交互服务

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L31: This is not a generic agent framework. It is the stateful core for products where one persona gets to know the same
> L42: Four crates keep domain logic, model access, persistence, and the HTTP service separate. Run `eros-engine-server` a

## 星数曲线

```mermaid
xychart-beta
    title "etherfunlab/eros-engine 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-12-03", "2026-12-10", "2026-12-19"]
    y-axis "stars" 77 --> 81
    line [79, 78, 79, 80]
```

2026-11-20 79 → 2026-12-19 80（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0599812b1149` · [字段定义](../../DATASET.md)*
