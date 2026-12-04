# promptdriven/pdd

⭐ 1,259 · Rust · MIT · 推送 2026-12-03 · [GitHub](https://github.com/promptdriven/pdd) · [官网](https://promptdriven.ai) · 组织维护

**面向开发者的提示优先开发工作流 CLI 与编码 agent 技能**

PDD 提供一个 `pdd` CLI 与一个 `/pdd` 技能（安装到 Codex/Claude Code/Gemini 等编码 agent），将提示文件与 Story 作为源、代码作为生成产物。工作流为：agent 依据请求编写 prompt/Story/测试，`pdd lint` 离线做结构检查（0 AI 调用），`pdd test` 在远程 Prompt Interpreter 上运行 Story 测试，`pdd PROMPT.md` 可在写代码前直接在浏览器/CLI/HTTP 服务中运行提示，人工在聊天或 GitHub PR 中批准后由 agent 实现并用 `pdd prove` 验证。依赖 Node.js 22.16+、Git、GitHub CLI 及至少一个编码 agent；远程执行需要访问 PDD 解释器服务；AI 调用有预算上限。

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

- 提示与 Story 作为源文件，代码由 agent 从已批准的提示生成
- `pdd PROMPT.md` 在写代码前直接运行提示（浏览器界面/CLI/HTTP 服务）
- `pdd lint` 离线结构检查，0 AI 调用、0 网络调用
- 人工审批门控：agent 不做合并决定，需要聊天或 PR 明确批准

## 适用场景

- 在写实现代码前先运行并验证新功能的行为
- 通过 Story 测试与 `pdd prove` 在 PR 中证明真实用户路径
- 用 product 模式规划多模块产品与共享契约
- 用 bug 模式以失败优先测试复现并修复缺陷

## 场景标签

`提示工程` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L5: In PDD, you write prompts and Stories first. Prompts are the source of truth for your owned modules; Stories describ
> L16: PDD is the `pdd` command and one `/pdd` skill (`$pdd` in Codex, `/pdd` in Claude Code) with on-demand references fo
> L20: You need Node.js 22.16.0 or newer (22.20.0+ for Autopilot), Git, and the GitHub CLI signed in with `gh auth login`.

## 星数曲线

```mermaid
xychart-beta
    title "promptdriven/pdd 星数(近 16 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 879 --> 1293
    line [926, 913, 932, 934, 935, 936, 937, 938, 990, 1030, 1063, 1094, 1118, 1186, 1219, 1259]
```

2026-11-01 926 → 2026-12-04 1,259（+333）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `37d93db0b524` · [字段定义](../../DATASET.md)*
