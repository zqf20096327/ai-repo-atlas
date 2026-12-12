# AlexGavrilov939/spec-dna

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/AlexGavrilov939/spec-dna) · 个人维护

**检查 Markdown 规格文档变更并给 AI 编码代理供给分段上下文的 CLI**

一个单一二进制的 CLI 工具，检查 git 仓库中的 Markdown 规格（需求、决策、规则）：拦截被改写的已接受决策、断裂的链接与 id、失效的代码引用、无测试的新需求，且只报当前变更新引入的问题。检查不调用模型、不联网。可在编码代理编辑前用 context 命令只提供所需章节；init 可为仓库写入变更流程、Claude Code 的 harness 与 eval 文件。支持与 Spec Kit、OpenSpec 的目录布局映射及导入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 检查不调用模型、不联网，单一二进制运行于 CI 与代理工作流
- context 命令按文件向代理供给所需章节而非整篇文档
- 变更流程支持 requirement delta：intent/spec/plan 分步、finish 应用后删除
- init 可映射 Spec Kit 与 OpenSpec 布局并提供 import 命令

## 适用场景

- 在 CI 中拦截破坏规格文档的代码变更
- 让编码代理编辑前只读取相关的规则与需求章节
- 为已有文档的仓库渐进接入规格检查流程

## 场景标签

 · 领域:开发者工具/文档与规格管理

## 证据(README 行号)

> L9: **Catch the changes that break your specifications, and give each AI agent only the parts that it needs.**
> L11: spec-dna checks the Markdown specifications in your git repository: requirements, decisions and rules. It runs in C
> L35: Before an edit, an agent runs `spec-dna context <file>`. It gets the rules and the sections for that file, not whol


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `92ed5aceb413` · [字段定义](../../DATASET.md)*
