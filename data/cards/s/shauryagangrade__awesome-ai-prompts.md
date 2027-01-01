# shauryagangrade/awesome-ai-prompts

⭐ 87 · HTML · MIT · 推送 2026-12-08 · [GitHub](https://github.com/shauryagangrade/awesome-ai-prompts) · [官网](https://awesome-ai-prompts.vercel.app) · 个人维护

**面向开发者的可复制粘贴 AI 编码提示词清单**

一个策展式提示词清单（awesome list），收录面向 AI 编码 agent 的复制粘贴式提示词，强调验证优先的工作流：读代码后再改、小步确认、以测试作护栏，要求 agent 给出 file:line 证据而非猜测。提示词以 Markdown 文件按类别组织，分单页与多段 [spec] 两种格式，工具无关，提供浏览目录网站、变更日志、翻译目录与贡献流程（含本地校验脚本与 CI 门禁）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按类别组织的复制粘贴式提示词，工具无关（Claude/ChatGPT/Copilot/Cursor/opencode 等）
- 验证优先设计：要求 agent 给出证据并运行命令，而非猜测
- 单页与多段 [spec] 两种格式，spec 提示词带硬约束与必需验证
- 提供浏览目录网站与 llms.txt 索引，贡献含本地校验脚本与 CI 门禁

## 适用场景

- 让 AI 编码 agent 按验证优先流程实现功能或修 bug
- 给 agent 代码评审任务时套用现成评审提示词
- 想为提示词清单贡献新条目时复用其工作流与门禁

## 场景标签

`提示工程` `精选清单` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L16: A curated list of copy-paste AI prompts for **any developer who uses AI coding
> L17: agents**. Unlike most prompt lists, these aren't one-off hacks - they're
> L43: - **Tool-agnostic** - works with Claude, ChatGPT, Copilot, Cursor, opencode,

## 星数曲线

```mermaid
xychart-beta
    title "shauryagangrade/awesome-ai-prompts 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-18", "2026-12-19", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 80 --> 88
    line [81, 82, 83, 84, 85, 87, 87]
```

2026-12-03 81 → 2027-01-01 87（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `8081e577e99c` · [字段定义](../../DATASET.md)*
