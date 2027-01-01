# DevanshSharmaT-T/AI-Skill-Manager

⭐ 9 · TypeScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/DevanshSharmaT-T/AI-Skill-Manager) · 个人维护

**AI 编程 agent 技能的包管理 CLI：安装/共享/发布 SKILL.md**

面向 Claude Code、Cursor、GitHub Copilot、Gemini CLI、Codex、Zed 六种 agent 的技能（SKILL.md 格式）包管理器，通过单个 CLI 完成安装、导出、发布。机制：将技能复制或符号链接到各 agent 读取的文件夹，自动检测已安装的 agent；用 lockfile 记录来源、版本与校验和供团队 sync；自带安全检查扫描技能内脚本的风险模式；官方 registry 为仓库的受保护分支，发布经 PR 审核与 CI 校验。需 Node.js ≥22.12，通过 npm 全局安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一份技能安装到六种 agent，支持 symlink 共享或逐目录复制
- lockfile（skills-lock.json）记录版本/校验和，团队可 sync 复现
- 安装前安全检查：扫描 curl|sh、凭据路径、prompt 注入等风险模式
- export 生成 .skillpkg（含 SHA256 校验），publish 经 PR 进官方 registry

## 适用场景

- 给多个 AI 编程 agent 统一安装和管理技能
- 团队用 lockfile 保证成员的技能版本一致
- 打包并发布自己编写的技能到公共 registry

## 场景标签

 · 领域:AI 编程工具/开发者工具

## 证据(README 行号)

> L3: Install, export and publish skills for AI coding agents: Claude Code, Cursor, GitHub Copilot, Gemini CLI, Codex and 
> L5: A skill is a folder with a `SKILL.md` file (the open Agent Skills format) plus any scripts or reference files it nee

## 星数曲线

```mermaid
xychart-beta
    title "DevanshSharmaT-T/AI-Skill-Manager 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 10
    line [4, 5, 6, 9, 9]
```

2026-12-18 4 → 2027-01-01 9（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5c38f369d362` · [字段定义](../../DATASET.md)*
