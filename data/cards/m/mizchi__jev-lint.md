# mizchi/jev-lint

⭐ 147 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/mizchi/jev-lint) · 个人维护

**用分类模型给代码做语义 lint 的 CLI 工具**

一个 npm 发布的 lint CLI：规则是一句话断言，由 ast-grep 匹配器选取代码位置，再把代码发给分类模型（Jev 或 OpenRouter/Gemini 上的决策模型），模型以校准概率回答，超过阈值即产出 finding。内置 121 条规则（68 个规则 ID），覆盖命名与实现矛盾、注释与代码不符、测试名与行为不符、shell 脚本隐蔽行为等。需要 Node.js 24+ 与 API key，匹配器本地运行、代码判定走 API；CI 可用提交的缓存免 key 运行。明确不覆盖编译器、类型检查器或 ESLint 已能判定的问题。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 121 条规则，每条为一个自然语言问题，模型以校准概率作答并按 cutoff 判定
- ast-grep 匹配器本地选取代码，仅匹配结果发送 API，支持 jev-lint-ignore 抑制并省 token
- 支持 CI 与 git hooks：review --base 标注 PR、init --pre-commit/--pre-push 写钩子
- 无 key 时 --dry-run 可离线预览文件与候选规则并估算费用

## 适用场景

- 检查注释/命名承诺与代码实际行为是否一致
- 审查提交信息与其 diff 是否相符、变更是否遵守仓库 AGENTS.md 指令
- 在 CI 中按 diff 行做增量 lint 以降低成本

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: A lint tool that uses Jev -- a fast classifier that
> L19: npx -y jev-lint --model openrouter:perplexity/pplx-decider-v1.3:free
> L74: Sixty-eight distinct rule IDs ship, most of them asked in several languages -- 121

## 星数曲线

```mermaid
xychart-beta
    title "mizchi/jev-lint 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 139 --> 148
    line [140, 142, 143, 144, 143, 144, 145, 146, 147, 147]
```

2026-11-27 140 → 2026-12-26 147（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `807a4bc084cf` · [字段定义](../../DATASET.md)*
