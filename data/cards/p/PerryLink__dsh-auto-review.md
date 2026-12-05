# PerryLink/dsh-auto-review

⭐ 256 · TypeScript · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/PerryLink/dsh-auto-review) · [官网](https://www.npmjs.com/package/dsh-auto-review) · 个人维护 · 中文 README

**给 DeepSeek Harness 加第二模型自动审批的插件**

面向 DeepSeek Harness 的社区审批插件（与官方无关）：当工具调用越过沙箱边界且策略为 ai 时，由只读审查子代理（工具白名单 read/glob/grep）读取脱敏证据并返回 {decision, reason, riskLevel} 裁决；审查失败走失败关闭 fallback（rejected/delegate/allow-once），拒绝理由经 callId 注回工具结果，全部决策可从会话日志重建。附带 /auto-review 会话命令、Web 审查面板、dsh-eval 代理评估引擎与独立 stdio MCP 服务器（确定性规则+缓存，无模型）。以 dsh plugin/npm 渠道安装，运行于 Node 环境。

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

- 只读审查子代理返回结构化 allow/deny 裁决，默认失败关闭
- 可选 Phocinae 本地非生成式后端（loopback 决策服务）
- dsh-eval：YAML 驱动的代理评估引擎，六类断言族与 CI 退出码门禁
- 独立 stdio MCP 服务器提供确定性拒绝/缓存重放路径

## 适用场景

- 让第二模型自动裁决代理的越界工具调用，减少人工点击
- 需要可审计的审批链（asked→verdict→decided 可从日志重建）
- 对 DSH 代理做回归门禁与压测/公平性评估
- 让 Claude Desktop 等外部 MCP 客户端消费确定性裁决路径

## 场景标签

`代码审查` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L9: 面向 DeepSeek Harness 的第二模型 AI 审批插件：当动作越过沙箱边界，一个只读审查子代理读取证据并返回带理由的裁决，默认失败关闭。
> L92: `dsh-auto-review` 在 `approval/request` answerer 链上加入第二模型：
> L237: `dsh-auto-review` 还附带一个 stdio **MCP 服务器**（`dsh-auto-review-mcp`），让外部 MCP 客户端（Claude、Codex 等）无需 harness 即可消费确定性裁决路径

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-auto-review 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-12-03", "2026-12-05"]
    y-axis "stars" 238 --> 257
    line [245, 239, 247, 248, 249, 250, 254, 253, 254, 255, 256, 256]
```

2026-11-02 245 → 2026-12-05 256（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `42e2584901ff` · [字段定义](../../DATASET.md)*
