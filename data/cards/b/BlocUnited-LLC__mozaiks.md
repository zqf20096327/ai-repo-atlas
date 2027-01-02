# BlocUnited-LLC/mozaiks

⭐ 25 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/BlocUnited-LLC/mozaiks) · 组织维护

**给开发者的可自托管 AI 应用工厂运行时：YAML 定义、生成并验证多租户应用**

Mozaiks 是一个可自托管的开源运行时，通过 Studio 创建与管理 AI 应用，借助 AG2 驱动的工作流编排完成规划、工具调用、人工审核与生成；生成的应用文件包含模块、页面、工作流、配置与品牌资产，并在激活前经契约校验。应用内建实时 UI、认证与计费，订阅权限门控作为运行时原语，基础设施以端口/适配器方式可替换。安装需 Python 3.11+、Node.js、MongoDB 与 Docker，从源码以可编辑方式安装，PyPI 上的 0.2.0 为旧版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 工作流编排基于 AG2，支持规划、工具调用与人工审核
- Genesis Build/Refinement Run 生命周期管理应用生成与增量修改
- 订阅→权限→功能门控为运行时原语，配置驱动适配器
- 生成产物经严格契约校验后才激活

## 适用场景

- 用自然语言描述需求，生成并迭代多租户 Web 应用
- 自托管 AI 应用并内建认证、计费与权限门控
- 在不丢弃已有产物的前提下对应用做增量修改

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L17: Mozaiks is an open-source AI app factory for building, running, and iterating on
> L22: - **Mozaiks Studio** for creating apps, continuing builds, and managing them.

## 星数曲线

```mermaid
xychart-beta
    title "BlocUnited-LLC/mozaiks 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-20", "2027-01-02"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-12-04 24 → 2027-01-02 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7d10662daf5c` · [字段定义](../../DATASET.md)*
