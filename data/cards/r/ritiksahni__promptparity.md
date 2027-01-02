# ritiksahni/promptparity

⭐ 4 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ritiksahni/promptparity) · [官网](https://www.npmjs.com/package/promptparity) · 个人维护

**AI agent 失败检测与离线回放测试工具**

面向 AI agent 的测试工具：记录每次测试运行中的模型回复，供后续在离线状态下重放，用同一份回复验证代码修复是否有效；通过 --repeat 量化失败频率，--max-calls 限制模型调用与费用；请求内容变化时拒绝服务已保存回复并指出首个变化字段。录像保存在本地 .promptparity/ 目录并排除出 Git。要求 Node.js 22+，无需 API key 即可运行离线 demo。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记录模型回复并在离线回放中复现失败，不联系模型即可调试
- --repeat 测量失败频率，--max-calls 限制模型调用预算
- 请求变更检测：指出首个变化的字段并拒绝旧回复
- 通过 OPENAI_BASE_URL/ANTHROPIC_BASE_URL 代理任意语言的 agent 客户端

## 适用场景

- 测试偶发的 agent 失败并在离线环境验证修复
- 评估 prompt 修改后退款策略等业务规则是否仍被遵守
- 在不改动应用的情况下用同一测试对比不同模型

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **Find out how often your AI agent fails. Replay the failures offline.**
> L5: Your agent test fails, then passes on the next try. PromptParity saves the model replies from each run so you can te
> L37: Your test runs again. PromptParity answers matching requests from the recording without contacting the model. Fix h

## 星数曲线

```mermaid
xychart-beta
    title "ritiksahni/promptparity 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-31 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0d54075cce74` · [字段定义](../../DATASET.md)*
