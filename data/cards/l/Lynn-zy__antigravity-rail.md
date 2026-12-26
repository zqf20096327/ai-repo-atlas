# Lynn-zy/antigravity-rail

⭐ 7 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Lynn-zy/antigravity-rail) · 个人维护 · 中文 README

**为 Antigravity 智能体提供行为护栏与侧边栏控制面板**

面向 Antigravity（Gemini 系编码智能体客户端）的零依赖行为护栏插件，由动态 `rules/AGENTS.md` 常驻规则、三个 fail-open 运行时 Hook（PostToolUse/PreInvocation）与侧边栏 Sidecar 面板组成。功能包括：单次写入行数限制（700/500/300 三档，超限只事后提醒不落盘拦截）、开场先回话与途中静默进度检测、工具摘要语言匹配（识别 9 种非拉丁脚本）。仅通过官方 rules/hooks/sidecar 契约运行，不改宿主 config.json 或系统提示词。需本机 Node.js >= 20，通过 git clone 加安装脚本部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分段写入护栏：700/500/300 行三档警戒线，超限仅注入一次事后提醒
- 先回话与静默进度检测：连续无正文调工具达档位即注入提醒
- 工具摘要语言匹配：识别 9 种非拉丁脚本，摘要跟随会话语言
- 零 npm 依赖、fail-open 设计，侧边栏面板实时切换开关与档位

## 适用场景

- 中文长对话中纠正智能体静默执行与英文工具摘要
- 限制模型单次写入上千行文件导致断流
- 不修改客户端二进制的前提下调整护栏规则与阈值

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: 零第三方依赖、零 CDP 注入的 Antigravity 行为护栏插件。仅通过官方 `rules`、`hooks` 与 `sidecar` 公开契约运行，不篡改客户端内置系统提示词或请求参数，在一个侧边栏面板中管理动态 `AGENT
> L31: Antigravity Rail 把动态生成的 `rules/AGENTS.md`、三个 `fail-open` 运行时 Hook（`PostToolUse` 与 `PreInvocation`）和侧边栏 Sidecar 面板组合
> L37: |运行开销|纯文本|纯 Node.js ESM（>= 20），0 个 npm 依赖，正常轮次 Hook 零额外上下文注入|

## 星数曲线

```mermaid
xychart-beta
    title "Lynn-zy/antigravity-rail 星数(近 5 点)"
    x-axis ["2026-12-07", "2026-12-19", "2026-12-21", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 8
    line [3, 5, 6, 7, 7]
```

2026-12-07 3 → 2026-12-26 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `dd241addf955` · [字段定义](../../DATASET.md)*
