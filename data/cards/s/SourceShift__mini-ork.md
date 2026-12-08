# SourceShift/mini-ork

⭐ 35 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/SourceShift/mini-ork) · [官网](https://miniork.dev) · 组织维护

**给 AI agent 的任务操作系统：用执行证据核验每次修复**

mini-ork 把一个目标变成跨多模型的计划化运行：classify→plan→execute→verify→reflect→improve，每个结论来自沙箱中的测试、类型检查与实际执行，而非模型自评。certify 命令复现 bug、用生成的不变量攻击补丁，在 Docker 沙箱中返回 PROVEN/REFUTED/UNVERIFIED 与 JSON 证书，可供 CI 门禁。提供安装脚本、git clone 源码安装与 PyPI 内嵌 SDK 两种形态；可选 ContextNest 本地记忆服务与 Zed 编辑器集成，并可作为 Claude Code/Codex/Gemini CLI 的插件。certify 需 Docker 与至少一条模型 lane。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- certify 命令生成不变量攻击补丁，输出 PROVEN/REFUTED/UNVERIFIED 判定与证据
- 验证栈含 tamper guard、base replay、mutation-adequacy 检查与盲写 spec 测试
- run 痕迹转为节点级过程奖励，GRPO 路由与经冲突检查的经验写入
- 可作为 Claude Code、Codex、Cursor、Gemini CLI 的插件，MCP 默认只读

## 适用场景

- 在 CI 中门禁 AI 生成的代码修复，只有 PROVEN 才合入
- 让编码 agent 读取运行历史、学习与成本上下文
- 多模型 lane 编排下运行 code-fix、refactor-audit 等配方

## 场景标签

`Agent 框架` `代码审查` `强化学习` · 领域:Agent 开发

## 证据(README 行号)

> L22: mini-ork turns a goal into a planned, executed, and **verified** run across a fleet of
> L73: That gives you the in-process primitives — `Crucible` (execution-anchored
> L179: mini-ork providers configure <lane> # hidden prompt; keys never touch argv

## 星数曲线

```mermaid
xychart-beta
    title "SourceShift/mini-ork 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-30", "2026-12-02", "2026-12-08"]
    y-axis "stars" 31 --> 36
    line [32, 35, 34, 35, 35]
```

2026-11-08 32 → 2026-12-08 35（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `482704b5f76b` · [字段定义](../../DATASET.md)*
