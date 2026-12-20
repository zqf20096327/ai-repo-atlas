# zernie/testbud

⭐ 22 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/zernie/testbud) · [官网](https://testbud.dev) · 个人维护

**为 Claude Code 配置做检测与测试的 CLI 工具**

testbud 是一个面向 Claude Code 配置的命令行检测工具：读取 CLAUDE.md、skills、hooks 与 subagents，输出 Integrity 与 Safety 的 A-F 评级并给出修复项。lint 与 test 不调用模型，test 使用脚本化模型并在沙箱中运行 hooks；eval 通过用户自己的 claude 或 codex CLI 调用真实模型。init 将工具添加为 dev dependency 并写入 CI workflow、测试与 hooks。lint 支持 Python、Rust、Go 等 11 种 linter，适用于非 JavaScript 仓库。数据不上传，无服务器、账号与遥测。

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

- audit/lint/test/eval 四类检查，其中 lint 与 test 不调用模型
- hooks 在沙箱中运行（macOS 内置、Linux 用 bubblewrap 与 socat），无可用沙箱时拒绝运行
- 全部数据留在本机：无服务器、无账号、无遥测
- 通过用户自己的 claude 或 codex CLI 运行 eval

## 适用场景

- 检查 Claude Code 配置中 subagent 引用的工具是否存在
- 在 CI 中验证 CLAUDE.md 标记的路径、脚本与 linter 规则真实有效
- 评估真实模型触发 skill 或遵守规则的频率
- 排查可能外泄 .env 等敏感数据的 subagent

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5:  Lint your CLAUDE.md. Test your skills, subagents and hooks.
> L6:  For Claude Code. Codex support is in progress.
> L43: - `eval` runs a real model through your `claude` or `codex` CLI.

## 星数曲线

```mermaid
xychart-beta
    title "zernie/testbud 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20"]
    y-axis "stars" 17 --> 23
    line [18, 20, 21, 22, 22]
```

2026-12-13 18 → 2026-12-20 22（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c3f54434d3c3` · [字段定义](../../DATASET.md)*
