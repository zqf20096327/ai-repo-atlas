# mithun50/relayai-gateway

⭐ 3 · Python · MIT · 推送 2026-11-11 · [GitHub](https://github.com/mithun50/relayai-gateway) · [官网](https://github.com/mithun50/relayai-gateway/blob/main/docs/API.md) · 个人维护

**把 opencode 模型包装为 OpenAI/Anthropic 兼容 API 的网关**

RelayAI 发现本机安装的 opencode 并在后台运行 `opencode serve`，在其前面提供 `/v1/chat/completions` 与 `/v1/messages` 两个端点，使任意 OpenAI 或 Anthropic 客户端（含 Claude Code）能够使用 opencode 的模型。以 Python 与 Node 双实现发布，各含 CLI、HTTP 服务器与 SDK，双方共享 `~/.relayai` 状态目录、版本号一致，并通过共享一致性测试套件验证行为相同。无第三方依赖，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 OpenAI 与 Anthropic 两种协议的兼容端点并模拟 tool calling
- Python 与 Node 双实现共享状态目录与一致性测试套件
- 单条命令管理后台服务（relayai start/stop），支持 `relayai claude` 启动 Claude Code
- 零依赖的 CLI/服务器/SDK 形态，日期式版本号

## 适用场景

- 让已有的 OpenAI 或 Anthropic SDK 客户端调用 opencode 中的模型
- 在 Claude Code 中接入 opencode 的模型
- 以本地网关方式统一管理 opencode 后台进程

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: RelayAI finds opencode, runs `opencode serve` in the background, and puts `/v1/chat/completions` and `/v1/messages` 
> L41: |`protocol`|OpenAI / Anthropic translation and emulated tool calling|

## 星数曲线

```mermaid
xychart-beta
    title "mithun50/relayai-gateway 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `a5c093bc51a8` · [字段定义](../../DATASET.md)*
