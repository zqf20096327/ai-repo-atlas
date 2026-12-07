# PerryLink/jevcore

⭐ 110 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/PerryLink/jevcore) · [官网](https://www.npmjs.com/package/jevcore) · 个人维护 · 中文 README

**给 DSH/MCP agent 提供类型化判断工具的决策层插件**

一个面向 DeepSeek Harness 与任意 MCP host 的决策层：以三个工具（jev_ask/jev_rank/jev_check）回答 noul（是/否）、choice、score 类类型化问题并返回校准概率，不生成散文。默认 provider=mock、egress=OFF，完全离线运行；每个功能在启动时打印外发契约，safety/context 两个门控默认关闭需显式开启。提供四个包：核心库、DSH 插件、MCP stdio 服务器，发送前对敏感字段与密钥形态做两遍脱敏。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 类型化问答返回校准概率，明确不写散文
- 默认离线（provider=mock、egress=OFF），每功能启动时打印外发报告
- safety/context 门控默认关闭，禁用时经测试验证不注册任何监听器
- 发送前两遍脱敏：敏感字段名替换 + 密钥形态模式匹配

## 适用场景

- 给 DeepSeek Harness 中的 agent 增加结构化判断能力
- 通过 MCP stdio 在非 DSH 的宿主中接入同一组判断工具
- 需要在默认无网络外发的环境下运行 agent 工具

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L36: |`jevcore-dsh`|The DSH plugin: one service, three tools, two opt-in gates|You are running DeepSeek Harness|
> L37: |`jevcore-mcp`|The same three tools over MCP, with a stdio binary|Your host speaks MCP but is not DSH|
> L61: |No network call unless you ask for one|Default provider is an offline mock; the live path needs both `provider: li

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/jevcore 星数(近 12 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-05", "2026-12-07"]
    y-axis "stars" 101 --> 113
    line [102, 103, 105, 107, 108, 109, 110, 111, 112, 111, 110, 110]
```

2026-11-07 102 → 2026-12-07 110（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e20149b79445` · [字段定义](../../DATASET.md)*
