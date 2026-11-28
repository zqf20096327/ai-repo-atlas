# PerryLink/jevcore

⭐ 111 · TypeScript · Apache-2.0 · 推送 2026-11-21 · [GitHub](https://github.com/PerryLink/jevcore) · [官网](https://www.npmjs.com/package/jevcore) · 个人维护 · 中文 README

**为 DSH/MCP agent 提供类型化判定问答的插件**

jevcore 是面向 DeepSeek Harness 与 MCP 宿主的判定层：不生成散文，只回答三类类型化问题（noul 是/否、choice、score），返回校准后的概率。提供三个包——框架无关的 core、DSH 插件（三个工具加两个可选门控）、MCP stdio 服务器。默认 provider 为离线 mock、出口为 OFF，不做网络调用；每个功能在启动时打印出口报告，敏感值经两遍脱敏后才发送。需要 Node >=20（DSH 插件需 ^22.19 || >=24）。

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

- 类型化问答接口：noul/choice/score 返回校准概率而非文本
- 默认离线 mock provider，出口 egress=OFF，逐功能打印出口报告
- 敏感字段与密钥形状的两遍脱敏（password/token/sk-/JWT 等）
- safety 与 context 两个门控默认关闭，需显式 opt-in

## 适用场景

- 给 DeepSeek Harness 里的 agent 接入判定式问答
- 在 MCP 宿主中以 stdio 服务器形式运行同一套判定工具
- 需要对模型触发的工具调用做安全门控时显式启用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L33: |`jevcore`|The decisions. Imports nothing from DeepSeek Harness or Cordis.|You want Jev in a plain script, a servic
> L34: |`jevcore-dsh`|The DSH plugin: one service, three tools, two opt-in gates|You are running DeepSeek Harness|
> L35: |`jevcore-mcp`|The same three tools over MCP, with a stdio binary|Your host speaks MCP but is not DSH|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/jevcore 星数(近 14 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28"]
    y-axis "stars" 101 --> 113
    line [102, 103, 104, 102, 103, 105, 107, 108, 109, 110, 111, 112, 111, 111]
```

2026-10-26 102 → 2026-11-28 111（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `5aed3ee55f49` · [字段定义](../../DATASET.md)*
