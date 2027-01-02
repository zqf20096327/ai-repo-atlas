# jcmaker/prd-maker

⭐ 19 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/jcmaker/prd-maker) · 个人维护 · 中文 README

**给非开发者用访谈方式生成可被 AI 编码代理执行的 PRD.md**

以 Claude Code/Codex 插件形式提供的访谈式 PRD（产品需求文档）生成器：通过最多 10 个单题访谈收集 8 个必需要素，按 7 节模板生成纯 markdown 的 PRD.md。内置 SKILL.md 分步加载参考文件；根据用户首条消息区分开发者/非开发者轨道；未确认项标记 (assumption)；带 Python 结构校验脚本（validate_prd.py）自动修正，另提供 prd-to-html 生成离线 HTML 阅读视图。校验与转换需 Python 3.10+。面向不懂编程的产品构想者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 要素、≤10 题的自适应访谈，按用户技术水平切换提问轨道
- 输出 7 节纯 markdown PRD，含 agent 指令头、非目标与阶段化验收标准
- validate_prd.py 结构校验（6 项检查 + advisory），失败自动重写至 3 次
- prd_to_html.py 生成无外部资源的离线 HTML 视图

## 适用场景

- 不开发的创业者把想法整理成可执行的 PRD
- 开发者快速写出含非目标与验收标准的 agent 友好规格
- 把生成的 PRD.md 交给 Claude Code/Cursor/Codex 实现
- 团队用 HTML 视图审阅需求文档

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L13: **Describe your idea and get a `PRD.md` that an AI coding agent can execute. A plugin for Claude Code and Codex.**
> L17: prd-maker interviews you, then writes a PRD (product requirements document) from a template. **You do not need to k
> L130: The output is **one `PRD.md`** with seven sections. It is **pure markdown** with no tool-specific syntax. You can 

## 星数曲线

```mermaid
xychart-beta
    title "jcmaker/prd-maker 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-22", "2026-12-30", "2027-01-02"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-12-04 17 → 2027-01-02 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `33a488239417` · [字段定义](../../DATASET.md)*
