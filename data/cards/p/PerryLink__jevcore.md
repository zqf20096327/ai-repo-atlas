# PerryLink/jevcore

⭐ 98 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/PerryLink/jevcore) · [官网](https://www.npmjs.com/package/jevcore) · 个人维护 · 中文 README

**为 DSH 与 MCP 宿主提供类型化判断服务的插件库**

面向 agent 的决策层工具：将 noul（是/否）、choice、score 三类类型化问题交由 Jev 回答并返回校准后的概率，不产出文本。提供四个包：无依赖核心库、DeepSeek Harness 插件、MCP stdio 服务器与 CLI。默认 provider 为离线 mock、egress 关闭，逐功能打印出口报告；两个门控（safety/context）均需显式 opt-in，敏感字段与密钥形态做两遍脱敏，未决答案默认转 ask。live 路径需 TypeSafe 或 OpenRouter 密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四包一核心：core/DSH 插件/MCP 服务器/CLI 共享同一决策层
- 默认离线 mock 且 egress=OFF，每个功能在发送前打印出口报告
- safety 与 context 门控默认关闭，禁用时不注册任何事件监听器
- 两遍脱敏（敏感字段名+密钥形态匹配），并声明其局限

## 适用场景

- 让 DSH agent 在调用工具前经过 safety 门控判断
- 为非 DSH 的 MCP 宿主提供类型化决策工具
- 在 CI 或 shell 脚本中通过 jev 命令获取是/否与评分判断

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L15: Jev is not a chat model. It answers typed questions — `noul` (yes/no), `choice`, `score` — and returns
> L34: |`jevcore-dsh`|The DSH plugin: one service, three tools, two opt-in gates|You are running DeepSeek Harness|
> L35: |`jevcore-mcp`|The same three tools over MCP, with a stdio binary|Your host speaks MCP but is not DSH|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/jevcore 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-05", "2026-12-16", "2026-12-17"]
    y-axis "stars" 97 --> 113
    line [107, 108, 109, 110, 111, 112, 111, 110, 98, 98]
```

2026-11-18 107 → 2026-12-17 98（-9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `47546d8a6dd9` · [字段定义](../../DATASET.md)*
