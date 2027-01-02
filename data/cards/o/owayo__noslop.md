# owayo/noslop

⭐ 13 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/owayo/noslop) · 个人维护

**检测日语文本与代码注释中 AI 写作痕迹的 Rust linter**

noslop 是一个 Rust 编写的 linter，针对日语文档、代码注释、静态字符串与 JSX/HTML 文案，按固定规则指认 LLM 生成文本的常见特征：定型句式、对比句重复、句长过于整齐的节奏、教科书式排版等。判定基于字种、词句模式与句长统计，词性类规则使用内置形态素解析词典。输出区分 slop 与 readability 两条通道，并标注线索强度（强/中/弱）与严重度；明确定位为提示可疑位置而非判定作者。提供 MCP 服务器、Claude Code 钩子、技能安装等入口，可将修订指示以 Markdown/JSON/TOON 交给 AI agent 复查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置形态素解析词典的单一二进制文件，无需安装与配置即可运行
- 每条指摘附带线索强度（强/中/弱）与严重度，不汇总为分数
- 支持 MCP 服务器与 Claude Code 钩子，让写作的 AI 自行复查修订
- 支持 git diff 增量检查、修订前后对比与本地语料校准（calibrate）

## 适用场景

- 在 CI 中检查提交的日语文档与代码注释
- 通过 Claude Code 钩子在写入 Google 文档等平台前自动复查文本
- 用 noslop diff 核对修订后是否丢失数字或固有名词
- 以 Rust 库形式嵌入其他应用做 Markdown/文本检查

## 场景标签

 · 领域:开发工具/文本检查

## 证据(README 行号)

> L17: noslop は、日本語の文書やコード内のコメント・静的な文字列・JSX/HTML の文言を対象に、LLM が書いた文章に出やすい癖を決まった規則で指摘する Linter です。`と言えるでしょう` のような定型句、`〜ではなく`
> L33: - **AI エージェントに渡せる**: 直す箇所をルールごとにまとめた改稿指示を、Markdown・JSON・TOON（同じ内容を少ないトークンで表す形式）で出せる。MCP サーバー（`noslop mcp`）、Claude C

## 星数曲线

```mermaid
xychart-beta
    title "owayo/noslop 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-04 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `26ae25d6e3e3` · [字段定义](../../DATASET.md)*
