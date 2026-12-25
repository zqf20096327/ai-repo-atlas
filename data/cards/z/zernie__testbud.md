# zernie/testbud

⭐ 22 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/zernie/testbud) · [官网](https://testbud.dev) · 个人维护

**为 Claude Code 配置做 lint 与测试的 CLI 工具**

针对 Claude Code 配置（CLAUDE.md、skills、subagents、hooks）的检查工具：audit 在本机读取文件并按 Integrity/Safety 给出 A-F 评级；lint 与 test 不调用模型、可在 CI 中使构建失败，test 在沙箱中运行 hooks；eval 通过用户自己的 claude 或 codex CLI 用真实模型度量规则/技能触发率。以 npm 包分发，Node 22.12+，无服务器、不上传数据；Codex 支持进行中，其他 agent 尚未支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- audit 对配置的完整性与安全（数据泄露风险）分级并给出修复建议
- lint 与 test 不调用模型，test 使用脚本化模型并在沙箱运行 hooks
- eval 经用户 claude/codex CLI 用真实模型度量技能触发与规则遵循
- 支持 rulesync、Ruler、npx skills 同步的技能，识别 11 种 linter

## 适用场景

- 检查 CLAUDE.md 中标记的路径、脚本与 linter 规则是否真实存在且启用
- 在 CI 中测试 hooks 与 skills 是否按预期运行
- 用真实模型度量 skill 触发率与规则遵循率
- 排查公开插件中 agent 不可用的工具或泄露配置

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5:  Tests for your Claude Code setup: check CLAUDE.md references, test skills, subagents and hooks.
> L10: ✓ **No model unless you say yes:** `lint` and `test` never call one, and `audit` asks first. `test` uses a scripted
> L42: - `test` runs your hooks in a sandbox: built into macOS, `bubblewrap` and `socat` on Linux. Where no sandbox works,

## 星数曲线

```mermaid
xychart-beta
    title "zernie/testbud 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-25"]
    y-axis "stars" 17 --> 23
    line [18, 20, 21, 22, 22]
```

2026-12-13 18 → 2026-12-25 22（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `eed7d8977cb6` · [字段定义](../../DATASET.md)*
