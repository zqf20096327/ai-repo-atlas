# doronp/jevc

⭐ 10 · TypeScript · Apache-2.0 · 推送 2026-11-17 · [GitHub](https://github.com/doronp/jevc) · [官网](https://www.npmjs.com/package/jev-compiler) · 个人维护

**把 agent 规则文本编译成可在代码中计算的确定性门控**

jevc 读取 agent 指令文件（CLAUDE.md、AGENTS.md、.cursorrules 等），把其中的决策类规则编译为「少数类型化问题 + 代码中计算裁决」的 Jev 程序：问题由非生成式概率模型 jev-1.13.0 回答，裁决由 reducer 在普通代码中算出，可读、可 diff、可单测。面向给 LLM 判断逻辑做门控的开发者（PreToolUse 钩子、工具调用护栏、路由器、输出验证器）。限制：只编译决策类内容，生成与流程类规则不编译；裁决模型为闭源 TypeSafe 模型。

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

- 把 markdown 规则编译为类型化问题 + 代码 reducer，裁决可单测
- 扫描项目中的指令文件并分类可强制执行与不可执行的规则
- 支持 PreToolUse 钩子、TypeScript SDK、LangChain、JSON 等多种接入面
- 内置 58 条离线录制 fixture，无 API key 即可运行测试

## 适用场景

- 把『未经用户明确要求不得提交』这类 CLAUDE.md 规则变成可测试的门控
- 为 agent 工具调用加确定性的安全护栏
- 在模型路由或输出验证环节获得可复现的裁决

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L1: jevc compiles natural-language rules into typed questions plus a reducer in ordinary code
> L15: It is for anyone shipping a gate an LLM currently judges — a Claude Code `PreToolUse` hook,
> L17: reproducible and reviewable.

## 星数曲线

```mermaid
xychart-beta
    title "doronp/jevc 星数(近 3 点)"
    x-axis ["2026-10-18", "2026-12-27", "2027-01-02"]
    y-axis "stars" 7 --> 11
    line [8, 10, 10]
```

2026-10-18 8 → 2027-01-02 10（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `10d678df1481` · [字段定义](../../DATASET.md)*
