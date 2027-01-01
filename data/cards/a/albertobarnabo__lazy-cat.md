# albertobarnabo/lazy-cat

⭐ 61 · JavaScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/albertobarnabo/lazy-cat) · 个人维护

**约束编码 agent 克制输出的单个 markdown 技能文件**

lazy-cat 是一个由单个 markdown 文件构成的 Claude Code 技能，用于约束编码 agent 的行为：改动前先定位所有需要触及的代码位置，优先复用仓库现有实现、标准库、平台能力与已装依赖，新包仅作最后手段；不添加未要求的功能、包装器或预留代码，替换旧实现时同步删除旧代码，同时保留输入校验、数据安全、安全与无障碍相关检查。支持通过 Claude Code 插件市场安装，或经 npx 脚本写入 GEMINI.md/AGENTS.md，亦支持手动复制 SKILL.md。README 声明其不实际节省 token，且替代作者早前的 think-twice 与 surgical 两个技能。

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

- 单文件技能，两条命令即可安装到 Claude Code
- 优先复用现有实现与标准库，新包为最后手段
- 不生成未要求的功能，替换时删除旧代码
- 通过 npx 脚本兼容 Gemini CLI 与 Codex（写入 GEMINI.md/AGENTS.md）

## 适用场景

- 希望编码 agent 只做被要求的最小改动
- 减少 agent 生成的多余错误类、包装器等代码
- 在 Claude Code、Gemini CLI、Codex 中统一安装该行为约束

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L11: lazy-cat is one markdown file that stops your coding agent from building things you didn't ask for. Install is two 
> L45: Claude Code:
> L58: That adds a marked block to your `GEMINI.md` and `AGENTS.md` and leaves the rest of those files alone. Add `--proje

## 星数曲线

```mermaid
xychart-beta
    title "albertobarnabo/lazy-cat 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-20", "2026-12-21", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 49 --> 62
    line [50, 57, 58, 59, 61, 61]
```

2026-12-03 50 → 2027-01-01 61（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `6aefb1f74fb9` · [字段定义](../../DATASET.md)*
