# Podwarden/leanprompt

⭐ 4 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Podwarden/leanprompt) · [官网](https://github.com/Podwarden/leanprompt) · 组织维护

**审计 LLM 应用 token 浪费的编码 agent 技能集**

以 SKILL.md 技能形式部署到编码 agent（Claude Code/Codex/Cursor 等）的工具：读取项目代码，列出全部 LLM 调用，按规则检查可缓存前缀是否被破坏、截断重试是否重复发送、历史是否整段重发等问题，排序发现项并给出经确认后应用的 diff，可用 usage logger 做前后测量。共 7 个技能，含自托管引擎规则（vLLM/SGLang）。预发布阶段，需 Node 20.19+，无遥测、无代理、无托管服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- /leanprompt audit 发现每个 LLM 调用并按 token/时间损失排序
- /leanprompt fix 检查发现项、生成 diff、经确认后应用
- /leanprompt measure 用 usage logger 做前后对比数字
- 七个技能：audit、prefill-cache、generation-economy、prompt-diet、measure-loop 等

## 适用场景

- 排查应用为什么 LLM 账单随流量增长异常
- 修复 system prompt 首行时间戳导致缓存失效的问题
- 在 CI 中对 PR 标注 LLM 用量分数

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: Skills for your coding agent, by the LM Warden Team, that find where an LLM-powered app pays for tokens it does not 
> L23: leanprompt is pre-release. It needs Node 20.19 or newer, shows every file it will write and asks before writing. Wo
> L25: Your app calls an LLM on every request, and the bill grows with traffic. Somewhere a timestamp sits on the first li

## 星数曲线

```mermaid
xychart-beta
    title "Podwarden/leanprompt 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-17 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `f41a5dc8b2c2` · [字段定义](../../DATASET.md)*
