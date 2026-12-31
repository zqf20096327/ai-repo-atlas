# hanishrao/context-kit

⭐ 15 · TypeScript · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/hanishrao/context-kit) · [官网](https://ck.collectiveai.tools) · 个人维护

**扫描仓库并校验/修复 agent 上下文文件的开发者 CLI 工具**

读取仓库 manifest 与 lockfile，对 AGENTS.md/CLAUDE.md/Cursor rules 做确定性校验：输出 0-100 评分、过期版本/冲突命令/密钥泄漏等 findings，以 diff 形式预览并应用修复，生成带校验脚本的 setup 包，并经 GitHub Action 在 CI 中检测漂移。核心机制是确定性的 manifest 比对，README 声明不调用 LLM、不执行仓库命令；支持 JS/TS、Python、Go、Rust、Java、PHP、Ruby 七种生态与 monorepo。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 manifest 的确定性 doctor 评分与 red/green diff 修复预览
- GitHub Action 在每个 PR 上发布评分并在漂移时使 CI 失败
- 从 lockfile 读取精确版本，覆盖 7 种语言生态与 monorepo 子包
- 10 个自带权限与 token 成本声明的 skills 清单

## 适用场景

- 升级依赖后让 agent 上下文文件同步保持准确
- 为 Claude Code/Cursor 生成基于本仓库真实命令的 AGENTS.md
- 在 CI 中拦截上下文文件与 manifest 的漂移
- 审计上下文文件中的过期命令与泄漏密钥

## 场景标签

 · 领域:开发者工具/AI agent 工作流

## 证据(README 行号)

> L15: context-kit scans your real repo, doctors your existing agent context (`AGENTS.md` / `CLAUDE.md` / Cursor rules), s
> L42: Agent context files rot silently. Versions move, scripts get renamed, commands disappear — and your agent confident
> L115: Zero dependencies, Node ≥ 18, `--dir` / `--json` supported. Or add the Action and context can never silently go st

## 星数曲线

```mermaid
xychart-beta
    title "hanishrao/context-kit 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-02 15 → 2026-12-31 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a8480e410d0a` · [字段定义](../../DATASET.md)*
