# aijacob/baseload

⭐ 4 · JavaScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/aijacob/baseload) · [官网](https://www.npmjs.com/package/@aijacob/baseload) · 个人维护

**为 CLAUDE.md 等 agent 指令文件计量 token 预算并在 CI 强制执行的工具**

面向 Claude Code、Codex、Cursor、GitHub Copilot 四类 agent，统计每次会话预加载的指令文件 token 量，区分始终加载与按需加载两列，输出最重段落与问题清单（broken-import、codex-limit 等 9 类）。按各厂商文档规则建模计数细节，预算写入 .baseload.json 后由 GitHub Action 在 PR 上评论并阻断超支。提供 CLI、GitHub Action、Claude Code 插件（技能+hook）与 MCP server 四种形态，零依赖、无网络调用，token 估计离线进行并对照 o200k_base 分词器校准。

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

- 按 agent 区分始终加载/按需加载的 token 计量与最重段落定位
- GitHub Action 在 PR 评论增量并强制预算，超支置 exit 1
- Claude Code 插件含裁剪技能与编辑后 hook（不阻断编辑）
- 离线 token 估计器：282 个文件上中位数误差 2.1%

## 适用场景

- 在 CI 里阻止 PR 让 agent 指令文件膨胀超出预算
- 诊断 monorepo 中各包的 agent 上下文开销
- 给无内置加载模型的 agent（如 Gemini CLI）配置自定义计量规则

## 场景标签

 · 领域:开发者工具/agent 工作流

## 证据(README 行号)

> L24: baseload measures that total for Claude Code, Codex, Cursor and GitHub Copilot, shows which sections weigh the most
> L44: Each agent loads some files at the start of every session and others only when they become relevant. baseload sorts

## 星数曲线

```mermaid
xychart-beta
    title "aijacob/baseload 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2026-12-31 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d84c784cb9aa` · [字段定义](../../DATASET.md)*
