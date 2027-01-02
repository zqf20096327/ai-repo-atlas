# danielwh2/afm

⭐ 4 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/danielwh2/afm) · [官网](https://www.npmjs.com/package/afm-md) · 个人维护

**给 coding agent 的 Markdown 数据/指令边界规范与编译工具**

定义 afm/0.1 规范：Markdown 文件内容默认为被动数据，仅经权威标记（user > repo > agent > external 的信任层级与 [!RULE]/[!FACT]/[!DATA]/[!EXAMPLE] callout）进入指令。提供零依赖的 TypeScript 与 Python 解析/编译/lint/序列化实现，按文件 glob 与 phase 作用域编译 prompt 通道，输出 XML 边界标签并保持静态前缀可缓存。面向使用 .md 存储规则与记忆的 agent 开发者，需在调用模型前由工具编译才能生效（README 明确声明该边界）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 GitHub/Obsidian 标准 callout 语法，文件在无插件环境下正常渲染
- 权威层级 user > repo > external：外部规则降级为不可信数据并转义 XML 边界标签
- splitPromptChannels 拆分稳定前缀与易变后缀，README 给出可复现 benchmark 脚本
- TypeScript 与 Python 双实现共享同一 conformance 测试套件，零运行时依赖

## 适用场景

- 防止 GitHub issue 等外部内容向 agent 注入可执行规则
- 压缩传入模型 prompt 的 token 量并提高前缀缓存命中
- 在 PR 与提交阶段对 agent 写入的 .md 文件做 lint 检查

## 场景标签

`Agent 记忆` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: **AFM (`afm/0.1`)** fixes that with one default: **everything in a Markdown file is passive data unless explicitly m
> L17: 1. **Stop prompt injection and accidental rules.** Plain prose, regular blockquotes, and agent notes stay passive. 
> L154: |`src/`|Zero-dependency TypeScript parser, compiler, linter, serializer, and CLI|

## 星数曲线

```mermaid
xychart-beta
    title "danielwh2/afm 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-18 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `618f8e3128c6` · [字段定义](../../DATASET.md)*
