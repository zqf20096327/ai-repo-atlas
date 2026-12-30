# KyaniteLabs/tastecheck

⭐ 15 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/KyaniteLabs/tastecheck) · [官网](https://kyanitelabs.github.io/tastecheck/) · 组织维护

**给 AI 编码代理用的前端设计审查与发布门禁工具包**

TasteCheck 是面向编码代理的 20 个 Markdown 技能集：通过设计访谈生成设计系统文档，执行 deslop 清理 AI 生成的通用 UI 特征，并以浏览器审计作为发布门禁输出 SHIP/HOLD 判定。门禁通过 CDP 驱动本地 Chrome 运行 18 个命名探针（键盘可达性、对比度、缩放回流、泄漏密钥、模板 slop 等），fail-closed 并写 evidence.json 与 report.html。技能无需 Node，CLI 审计需 Node 22+ 与本地 Chrome；另有 Hermes 原生插件可在任务完成前强制过门禁。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20 个 Markdown 技能，任何能读文件的代理均可使用
- CDP 驱动本地 Chrome 的 18 探针审计，fail-closed 输出 SHIP/HOLD
- 每个检查须给出证据（选择器/URL/数值/控制台行）方可计为通过
- 带标注测试语料与 CI 回归门禁，并公开声明有效性验证状态为 BLOCKED

## 适用场景

- AI 生成的 UI 看起来千篇一律，需要去除模板化特征
- 发布前对页面做可访问性与布局回归检查
- 为团队固定一套设计方向并让代理遵循

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **Your AI-built UI stops looking AI-built.** TasteCheck is a set of skills for coding agents. A short design intervi
> L20: Skills are plain Markdown, so any agent that can read files can use them. Slash commands are for Claude Code.

## 星数曲线

```mermaid
xychart-beta
    title "KyaniteLabs/tastecheck 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-30"]
    y-axis "stars" 11 --> 16
    line [12, 13, 14, 15, 15]
```

2026-12-01 12 → 2026-12-30 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `aff00e5390dd` · [字段定义](../../DATASET.md)*
