# ontomato-ai/OntoPlato

⭐ 41 · TypeScript · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/ontomato-ai/OntoPlato) · [官网](https://github.com/ontomato-ai/OntoPlato/blob/main/docs/README.md) · 组织维护 · 中文 README

**面向企业的开源本体平台：治理数据身份权限并用 Agent 查询分析**

基于 Ontomato 核心的开源本体平台发行版，扩展多域身份与 RBAC/ABAC 治理、组织数据范围、身份与花名册插件、企业数据适配器、Praxis 工作流运行时及工作台发行版。部署需 Docker 26+、Python 3.8+ 与 openssl，通过 docker compose 拉取镜像运行，首次使用需创建业务域、配置模型提供方与聊天/嵌入模型、连接数据源并构建本体。内置 20 个 ontoplato-* Agent 技能，可经 npx 安装供平台内外 Agent 使用，支持 Java SPI 数据适配器插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多域身份与 RBAC/ABAC 治理及组织数据范围
- 内置数据适配器并支持 Java SPI 加载外部适配器插件（官方含达梦、IBM DB2、Oracle）
- 20 个 ontoplato-* Agent 技能中英双语，供平台内外 Agent 共用
- Docker Compose 一键部署，含沙箱预检与随机密钥生成

## 适用场景

- 企业多部门数据源的统一本体建模与受权限约束的查询分析
- 需要按业务域隔离管理身份、角色与数据范围的组织
- 为平台内或外部 Agent 安装使用本体查询/建模技能

## 场景标签

`知识图谱` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: OntoPlato is an open-source ontology platform distribution built on top of Ontomato. It extends the Ontomato core wi
> L47: 2. Sign out and sign in as the domain administrator. Under **System Settings → Models → Providers and Models**, add
> L62: OntoPlato maintains all **20 built-in `ontoplato-*` Agent Skills** centrally under `skills/` (`skills/zh/` and `ski

## 星数曲线

```mermaid
xychart-beta
    title "ontomato-ai/OntoPlato 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 7 --> 44
    line [10, 13, 15, 16, 22, 33, 35, 36, 37, 38, 40, 41]
```

2026-12-03 10 → 2026-12-19 41（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `0eeee53ca0d1` · [字段定义](../../DATASET.md)*
