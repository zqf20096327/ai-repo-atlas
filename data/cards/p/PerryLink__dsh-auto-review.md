# PerryLink/dsh-auto-review

⭐ 261 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/PerryLink/dsh-auto-review) · [官网](https://www.npmjs.com/package/dsh-auto-review) · 个人维护 · 中文 README

**DeepSeek Harness 审批链上的第二模型自动审查插件**

面向 DeepSeek Harness 的社区插件，在 approval/request 瀑布上加入只读审查子代理：动作越过沙箱边界时读取工作区证据（read/glob/grep 白名单）与脱敏的工具调用参数，返回结构化 {decision, reason, riskLevel} 裁决，默认失败关闭；拒绝理由会注入被拒工具结果供调用模型学习。全部决策经 autoReview/* 会话事件可从日志重建。宿主不支持 preset 时降级为无工具审查并显式标注 degraded。附带 dsh-eval 评估引擎与独立 stdio MCP 服务器（仅确定性规则+缓存，无模型）。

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

- 只读审查子代理返回结构化 allow/deny 裁决并反馈理由给模型
- 失败关闭策略：崩溃/超时/schema 不匹配经 fallbackPolicy 处理
- 会话命令 /auto-review on|off|status|approve 与 Web 审查面板
- 附带 dsh-eval YAML 驱动评估引擎与独立 MCP 服务器

## 适用场景

- 给 DSH 代理的 bash/write 等越界操作加第二模型审批闸门
- 无人值守会话中自动裁决并把拒绝理由反馈给代理
- 用 dsh-eval 对代理工具轨迹做 CI 回归门禁
- 通过 MCP 让外部客户端复用风险规则与裁决缓存

## 场景标签

`代码审查` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的第二模型 AI 审批插件：当动作越过沙箱边界，一个只读审查子代理读取证据并返回带理由的裁决，默认失败关闭。0.2.1+ 宿主开箱注册随包只读 Agent Preset；宿主不具备 pres
> L112: `dsh-auto-review` 在 `approval/request` answerer 链上加入第二模型：
> L187: |`dsh-eval`|CLI|YAML 驱动的代理评估引擎（`bin/dsh-eval.mjs`）|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-auto-review 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 252 --> 262
    line [254, 253, 254, 255, 256, 257, 259, 260, 261, 261]
```

2026-11-18 254 → 2026-12-17 261（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `ea34636f3549` · [字段定义](../../DATASET.md)*
