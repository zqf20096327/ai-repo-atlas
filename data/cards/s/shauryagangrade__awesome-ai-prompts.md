# shauryagangrade/awesome-ai-prompts

⭐ 82 · HTML · MIT · 推送 2026-12-04 · [GitHub](https://github.com/shauryagangrade/awesome-ai-prompts) · [官网](https://awesome-ai-prompts.vercel.app) · 个人维护

**面向开发者的可复制粘贴 AI 编码 agent 提示词清单**

为使用 AI 编码 agent 的开发者整理的可复制粘贴提示词列表，内容为强调验证而非猜测的工作流：先读代码再修改、小步确认、以测试为护栏。每条提示词自包含，可粘贴到任意支持文本提示的 agent 中使用。提供单页与带硬约束的多段 spec 两种格式，按类别目录组织，配套 changelog、链接与一致性 CI 检查脚本，以及静态站点浏览目录。翻译须由人工编写并测试，不使用机器翻译。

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

- 工具无关：可粘贴到 Claude、ChatGPT、Copilot、Cursor、opencode 等
- 验证优先：每条提示词要求提供证据与可验证结果
- 两种格式：单页提示词与多段 spec 提示词（带硬约束与必需验证）
- 提供静态站点目录与 llms.txt agent 索引

## 适用场景

- 让 AI 编码 agent 解释仓库时要求给出 file:line 证据
- 为大型高风险功能实现获取带验证步骤的 spec 提示词
- 复用贡献新提示词、修复 issue 的 agent 工作流

## 场景标签

`提示工程` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L16: A curated list of copy-paste AI prompts for **any developer who uses AI coding
> L41: ## Why these are different {#quality-standards}

## 星数曲线

```mermaid
xychart-beta
    title "shauryagangrade/awesome-ai-prompts 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-13", "2026-12-04", "2026-12-05"]
    y-axis "stars" 75 --> 83
    line [76, 77, 80, 81, 82, 82]
```

2026-11-02 76 → 2026-12-05 82（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `4df8cdab78b2` · [字段定义](../../DATASET.md)*
