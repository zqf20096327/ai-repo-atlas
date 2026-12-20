# PerryLink/jevcore

⭐ 93 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/jevcore) · [官网](https://www.npmjs.com/package/jevcore) · 个人维护

**为 agent 框架提供类型化判断的 MCP/DSH 插件，默认离线**

jevcore 是一个决策层包族：把 agent 中的判断抽象为三类类型化问题（noul 是/否、choice、score），由 provider 返回校准后的概率而非散文；默认 provider=mock、egress=OFF，不发起网络调用，每个特性在启动时打印自身的外发契约，敏感字段与密钥形态在发送前做两遍脱敏。提供四个包：核心库、DeepSeek Harness 插件、MCP stdio 服务器、CLI；live 路径需显式配置 TypeSafe 或 OpenRouter 密钥。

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

- 类型化问答接口：noul/choice/score 返回校准概率，不做散文生成
- 默认离线 mock，逐特性外发报告，两个安全门控均需显式 opt-in
- 发送前两遍脱敏：敏感字段名替换 + 密钥形态模式匹配
- 同一核心适配四种形态：核心库、DSH 插件、MCP 服务器、CLI

## 适用场景

- 让 DeepSeek Harness 中的 agent 用概率判断代替自由文本决策
- 为支持 MCP 的宿主接入 stdio 决策工具
- 在 CI 或脚本中用 CLI 调用类型化判断
- 审计 agent 插件的数据外发行为并默认离线运行

## 场景标签

 · 领域:LLM 基础设施/Agent 工具

## 证据(README 行号)

> L34: |`jevcore-dsh`|The DSH plugin: one service, three tools, two opt-in gates|You are running DeepSeek Harness|
> L35: |`jevcore-mcp`|The same three tools over MCP, with a stdio binary|Your host speaks MCP but is not DSH|
> L17: gives an agent exactly that surface, and nothing more.

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/jevcore 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-05", "2026-12-16", "2026-12-20"]
    y-axis "stars" 92 --> 113
    line [109, 110, 111, 112, 111, 110, 98, 93]
```

2026-11-21 109 → 2026-12-20 93（-16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b674ee1280ea` · [字段定义](../../DATASET.md)*
