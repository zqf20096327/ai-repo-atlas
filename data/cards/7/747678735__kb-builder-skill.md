# 747678735/kb-builder-skill

⭐ 3 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/747678735/kb-builder-skill) · [官网](https://ainewhub.cn) · 个人维护 · 中文 README

**指导 AI 编码代理协作搭建本地优先 Git 版本化知识库的元技能**

一个 Meta-Skill（架构蓝图+参考示例），不是固定安装器：技能内容用中文编写，教 AI 编码代理先以只读方式检查宿主 OS、Python、Git 等环境，询问用户 vault 位置与工作方式，提出定制化搭建方案。检索分两层：L1 默认用纯 Python+PyYAML 实现字段加权 BM25（CJK bigram），L2 可选升级为关键词+语义 RRF 融合。依赖 Python 3.9+、PyYAML、git，支持 Windows/macOS/Linux 与多种编码代理，vault 为纯本地 Markdown，可用 Obsidian 等编辑器打开。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 层渐进式披露：全局触发词→技能速查→vault AGENTS.md→检索路由
- L1 纯 Python BM25 检索（<0.3s 冷启动），L2 可选 RRF 融合且失败时回退 L1
- 跨平台参考脚本由代理按宿主 OS 定制，支持 Windows/macOS/Linux
- vault 自包含规则：wiki 链接留在库内，Git 自动提交替代手动变更日志

## 适用场景

- 让编码代理在我的机器上搭建一个可 Git 版本管理的本地知识库
- 用 Obsidian 管理笔记，同时获得 BM25/语义混合检索能力
- 无需向量数据库与 GPU，从零开始低成本起步个人知识库

## 场景标签

`编码 Agent` `知识库管理` · 领域:编码与开发

## 证据(README 行号)

> L13: > **This repository is a Meta-Skill (architecture blueprint + reference examples), not a hardcoded installer.**
> L62: |**L1 (Default, Required)**|Day 1 up to ~300–500 pages|Field-weighted BM25 (`title×4, questions×3, keywords×3, summ
> L87: |**AI Coding Agents**|Claude Code, Codex, Antigravity, Cursor, Windsurf, Cline, or any agent reading `SKILL.md`|Mou

## 星数曲线

```mermaid
xychart-beta
    title "747678735/kb-builder-skill 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `2819bd399a04` · [字段定义](../../DATASET.md)*
