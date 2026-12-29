# agent-ix/quoin

⭐ 21 · Rust · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/agent-ix/quoin) · 组织维护

**为 Claude Code 等编码代理生成并核验规格说明的 CLI 工具**

Quoin 是命令行工具与 agent 插件，用 Quire 模块定义需求、验收标准及其关系的 Markdown 词汇表；提供规格编写、验证证据审计、测试矩阵检查等命令，agent 插件提供规格评审、规划与实现核对工作流。支持读取 Rust、Python、TypeScript、Java 等多语言测试并将其与验收标准绑定，支持 ReqIF 导入。运行需 Git 与 Node.js 22.18+，Linux（glibc 2.35+）或 macOS。合规文档生成命令已拆分至 Dossier v0.1.0。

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

- 规格编写与 Quire 验证：requirement/criterion/测试标签关联并生成矩阵
- evidence audit 记录测试结果并检查 mock，--strict 模式下缺失证据返回非零退出码
- agent 插件提供 specify/spec-review/spec-to-plan/spec-matrix/gap-analysis 等技能
- 支持 ReqIF 需求导入，兼容 OpenCode 与 GitHub Copilot 安装

## 适用场景

- 在规格驱动开发中让 AI 代理按 ISO 29148 对齐的需求文档工作
- 审计代码库中哪些验收标准缺少测试证据
- 将已有规格转为实现计划并核对实现

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Quoin is a command-line tool and agent plugin for authoring and verifying
> L10: which criteria have verification evidence. The agent plugin adds workflows for
> L25: For OpenCode, run `gh skill install agent-ix/quoin --all --scope user --agent opencode`.

## 星数曲线

```mermaid
xychart-beta
    title "agent-ix/quoin 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-27", "2026-12-29"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-30 20 → 2026-12-29 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `739a9e03e12b` · [字段定义](../../DATASET.md)*
