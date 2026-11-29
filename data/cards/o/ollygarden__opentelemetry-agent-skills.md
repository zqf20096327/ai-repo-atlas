# ollygarden/opentelemetry-agent-skills

⭐ 126 · Go · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/ollygarden/opentelemetry-agent-skills) · [官网](https://ollygarden.com/resources/agent-skills) · 组织维护

**给 AI 编码代理提供 OpenTelemetry 知识的开源技能包**

一组遵循 Agent Skills 规范的开源技能包，为支持该规范的编码代理提供 OpenTelemetry 知识：覆盖 Go/Java/JS/Python/.NET/Ruby/浏览器的 SDK 设置、Collector 配置与 OTTL、语义约定、升级评估与 CI/CD 观测等 20 个技能。设计为 token 高效的检索结构（查找表、索引、指向上游来源的脚本），声明不预设使用约定。提供 npx skills CLI、Claude Code 插件市场与 GitHub Packages npm 包三种安装途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20 个技能覆盖 OTel SDK、Collector、OTTL、语义约定、升级与 CI/CD 观测
- 遵循 Agent Skills 规范，支持任何兼容该规范的代理
- token 高效检索：小型查找表与指向上游真实来源的脚本
- 三种安装途径：npx skills CLI、Claude Code 插件市场、npm 包

## 适用场景

- 让编码代理在项目中正确配置 OpenTelemetry SDK 与 Collector
- 评估 OpenTelemetry 包与 Collector 升级的兼容性与风险
- 查找语义约定属性与 span 命名规则并检查合规性
- 编写与调试 OTTL 转换、过滤、采样语句

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: OllyGarden Agent Skills for OpenTelemetry are open source skills that give coding agents such as Claude Code, Cursor
> L10: They are designed for **token-efficient, agent-friendly retrieval**: small fetch tables, lookup indexes, and script

## 星数曲线

```mermaid
xychart-beta
    title "ollygarden/opentelemetry-agent-skills 星数(近 9 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-29"]
    y-axis "stars" 115 --> 127
    line [116, 117, 118, 119, 120, 116, 125, 126, 126]
```

2026-10-27 116 → 2026-11-29 126（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `a61ef85a1ef9` · [字段定义](../../DATASET.md)*
