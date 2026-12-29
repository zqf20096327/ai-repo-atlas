# NiobiumInc/niobium-skills

⭐ 14 · C++ · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/NiobiumInc/niobium-skills) · 组织维护

**引导 AI 编码代理构建 FHE 隐私计算应用的技能包**

Niobium 发布的 Agent Skills 格式（SKILL.md）技能集合，核心技能 fhe-application-design（Azimuth）提供十二阶段方法学，指导 AI 编码代理完成 FHE 应用的设计、方案选择、电路与参数选择、加密实现到 OpenFHE 环境部署与优化。设计阶段无需安装依赖；构建运行阶段需 Docker 拉取 FHE-dev 容器（含 OpenFHE fork 与 libnbfhetch）。支持任何遵循 Agent Skills 标准的编码代理，提供 npx、gh、Claude Code 插件市场及手动克隆等多种安装方式，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 十二阶段 FHE 应用设计方法学（Stage 0–11），覆盖隐私模型到部署优化
- FHE-dev Docker 容器内置 OpenFHE fork 与 libnbfhetch
- 兼容 Agent Skills 开放标准，支持 Claude Code、Codex CLI、Cursor 等代理
- 提供 npx/gh/插件市场/手动克隆四种安装方式

## 适用场景

- 让 AI 编码代理设计并实现基于 OpenFHE 的加密计算应用
- 在写代码前评估某个隐私计算需求的 FHE 可行性
- 为加密计算搭建客户端-服务端协议

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: AI Agent Skills by Niobium — portable `SKILL.md`
> L5: homomorphic encryption (FHE) applications. Each skill works with any agent that supports
> L13: A twelve-stage methodology (Stages 0–11) for designing and building Fully Homomorphic

## 星数曲线

```mermaid
xychart-beta
    title "NiobiumInc/niobium-skills 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-12", "2026-12-16", "2026-12-29"]
    y-axis "stars" 13 --> 16
    line [14, 15, 14, 14]
```

2026-11-30 14 → 2026-12-29 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ca121a25ad93` · [字段定义](../../DATASET.md)*
