# PerryLink/dsh-auto-review

⭐ 262 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/PerryLink/dsh-auto-review) · [官网](https://www.npmjs.com/package/dsh-auto-review) · 个人维护 · 中文 README

**为 DeepSeek Harness 审批请求提供第二模型自动裁决的插件**

面向 DeepSeek Harness 的社区审批插件：当动作越过沙箱边界时，由只读审查子代理（工具面限 read/glob/grep）读取工作区证据与脱敏参数，返回结构化裁决 {decision, reason, riskLevel}，默认失败关闭；拒绝理由会注入工具结果反馈给调用模型，全部决策可从会话日志（approval/asked→autoReview/verdict→approval/decided）重建。附带 YAML 驱动的代理评估引擎 dsh-eval（轨迹/prompt/压测断言、CI 退出码）与独立 stdio MCP 服务器（无模型的确定性拒绝+缓存重放路径）。宿主缺 preset 注册能力时降级为无工具审查并以 degraded:true 标注。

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

- 只读审查子代理返回结构化裁决，审查器崩溃/超时/schema 不匹配均走 fallbackPolicy 失败关闭
- 完整仅日志审计链，每次决策可从会话日志重建；含拒绝熔断器与一次性 /auto-review approve 覆盖
- 附带 dsh-eval 代理评估引擎（六类断言族、CI 门禁）与独立 NDJSON MCP 服务器
- DSH Desktop 内置市场可添加来源安装；Web GUI 提供会话头部 AI Review 审查面板

## 适用场景

- 让第二模型自动审批代理的 bash/write 等越界操作，无人在环时兜底拦截危险命令
- 用 dsh-eval 在 CI 中对 DSH 代理做回归门禁与轨迹断言
- 通过 MCP 服务器向 Claude Desktop 等外部客户端提供确定性的规则裁决路径
- 审计代理会话中的自动审批决策链

## 场景标签

 · 领域:开发者工具/Agent 安全

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的第二模型 AI 审批插件：当动作越过沙箱边界，一个只读审查子代理读取证据并返回带理由的裁决，默认失败关闭。0.2.1+ 宿主开箱注册随包只读 Agent Preset；宿主不具备 pres
> L214: ## dsh-eval —— 代理评估引擎
> L262: ## MCP 服务器（独立进程）

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-auto-review 星数(近 9 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-21"]
    y-axis "stars" 253 --> 263
    line [254, 255, 256, 257, 259, 260, 261, 262, 262]
```

2026-11-22 254 → 2026-12-21 262（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `55223dffb381` · [字段定义](../../DATASET.md)*
