# etherfunlab/eros-engine

⭐ 81 · Rust · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/etherfunlab/eros-engine) · [官网](https://eros.etherfun.xyz) · 组织维护 · 中文 README

**给 AI 陪伴产品开发者的 Rust 有状态核心引擎**

用 Rust 编写的 AI 陪伴引擎，将持久记忆、关系状态与角色一致性从提示词中解耦为可持久化的状态：双层记忆（共享层与每段关系私有层）、六维亲密度随时间衰减演化、角色决策引擎（PDE，规则加可选 LLM judge）、用户观点记录与可擦除的用户画像。提供 SSE 流式聊天与语音打断通道、群聊（最多 7 角色）、模拟世界与生活事件系统。分四个 crate 发布在 crates.io，服务端以 Docker 镜像分发，默认走 OpenRouter，可配置 OpenAI 兼容端点。官方 Web 客户端闭源，需自备 UI。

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

- 双层记忆：跨会话共享层加每段关系私有层（日记、纪念日回放）
- 六维亲密度模型，分级写入、时间衰减，影响回复与否及语气
- 角色决策引擎 PDE：规则加可选 LLM judge 决定回合走向
- 完整聊天通路：SSE 流式、语音打断通道、BYOK/BYOC、群聊导演

## 适用场景

- 为陪伴类产品提供跨会话记忆与关系状态的后端核心
- 嵌入自有 Rust 服务构建角色聊天、教练、导师类应用
- 需要 BYOK 让终端用户使用自己的模型端点的产品

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **An open-source Rust engine for AI companions that feel real: persistent memory, an evolving relationship model, an
> L31: This is not a generic agent framework. It is the stateful core for products where one persona gets to know the same
> L42: Four crates keep domain logic, model access, persistence, and the HTTP service separate. Run `eros-engine-server` a

## 星数曲线

```mermaid
xychart-beta
    title "etherfunlab/eros-engine 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-10", "2026-12-19", "2026-12-22", "2026-12-26"]
    y-axis "stars" 77 --> 82
    line [79, 78, 79, 80, 81, 81]
```

2026-11-27 79 → 2026-12-26 81（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `942e64545c18` · [字段定义](../../DATASET.md)*
