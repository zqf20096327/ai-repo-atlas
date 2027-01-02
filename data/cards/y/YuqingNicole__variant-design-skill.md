# YuqingNicole/variant-design-skill

⭐ 51 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/YuqingNicole/variant-design-skill) · [官网](https://variantdesign.xyz) · 个人维护 · 中文 README

**为 Codex 与 Claude Code 提供一稿生成三个可比设计方向的 agent 技能**

一个安装到 Codex/Claude Code 等 agent 中的技能包：读取设计 brief 后生成 A/B/C 三个共享任务与数据、各有取舍说明的设计方向，生成前先做快照，可回滚。含三种模式：Generate（自动识别场景、加载设计系统参考、生成 .tsx 或零依赖 HTML）、UX Review（基于 Nielsen Norman Group 研究的 13 类可用性评估）、Analyze（扫描现有代码提取设计 token、生成风格报告与迁移计划）。附带免费的远程 MCP 服务器用于检索带出处的设计参考，另有 React+Vite 交互式网站。安装需保留完整目录结构，依赖 Node.js 22+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次 brief 生成三个可比设计方向，各声明优化点与取舍
- UX Review 模式提供 13 类可用性评估（启发式、暗黑模式、WCAG 2.1 AA 等）
- Analyze 模式扫描现有代码提取设计 token 并导出 DTCG 格式供 Figma 使用
- 提供免费远程 MCP 服务器检索带出处与日期的设计参考

## 适用场景

- 在既有项目中让 agent 并行探索三个 UI 设计方向再择一深化
- 对现有页面做启发式与可访问性审计
- 从不一致的代码库中整合设计 token 并制定迁移计划

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: > Open-source agent skill for Codex and Claude Code that turns one design brief into three complete, comparable dire
> L33: ### Generate Mode (default)
> L38: 4. **Runs mechanical and visual quality gates** — scans generated code, checks that the three recorded directions a

## 星数曲线

```mermaid
xychart-beta
    title "YuqingNicole/variant-design-skill 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 49 --> 52
    line [50, 51, 51]
```

2026-12-04 50 → 2027-01-02 51（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a257670a9b3d` · [字段定义](../../DATASET.md)*
