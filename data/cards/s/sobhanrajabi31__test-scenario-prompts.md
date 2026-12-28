# sobhanrajabi31/test-scenario-prompts

⭐ 39 · HTML · MIT · 推送 2026-12-26 · [GitHub](https://github.com/sobhanrajabi31/test-scenario-prompts) · 个人维护 · 中文 README

**给 QA 用的 AI 提示词：把代码库变成可勾选的手工测试手册**

仓库主体是一段可复制到编码 Agent（Claude Code、Cursor、Copilot Chat）的提示词：Agent 按指定路径读取真实源码，生成单个独立 HTML（或 Markdown）测试手册，条目为「操作 + 可判定期望」格式，含稳定编号、环境配置章节、错误必须/不得出现的两张汇总表，并通过 localStorage 记录 pass/fail 进度、提供搜索与过滤。要求期望可判定、禁止虚构 API，歧义标注为 undefined behavior。无构建步骤、无依赖，填写占位符后即可运行；输出语言与 RTL 本地化可配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成单文件独立 HTML 测试手册，双击打开、离线可用
- 每行测试为可判定期望（精确字符串/数字/请求计数），禁止虚构 API 与模糊表述
- localStorage 版本化键记录 pass/fail/N-A 进度，含搜索、过滤与进度条
- 提示词分节配置项目类型、技术栈、文档语言与 RTL 本地化

## 适用场景

- 为已有代码库快速产出可执行的手工 QA 测试清单
- 测试人员按编号逐条勾选执行并追踪进度
- 排查守卫、回退与错误状态区分不清导致的静默回归

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A single prompt that turns any codebase into a complete, interactive manual-QA test book.**
> L5: Feed it your source files. Get back one standalone HTML file — hundreds of judgeable test cases in Action and Expect
> L82: **1. Copy the prompt** into your agent (Claude Code, Cursor, Copilot Chat — anything that can read files and write 

## 星数曲线

```mermaid
xychart-beta
    title "sobhanrajabi31/test-scenario-prompts 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-26", "2026-12-28"]
    y-axis "stars" 37 --> 40
    line [38, 39, 39]
```

2026-11-29 38 → 2026-12-28 39（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 low · 依据 README sha `8ead2b92324e` · [字段定义](../../DATASET.md)*
