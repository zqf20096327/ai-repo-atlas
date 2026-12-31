# Massimiliano81/karabakom

⭐ 4 · Java · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Massimiliano81/karabakom) · [官网](https://massimiliano81.github.io/karabakom/) · 个人维护

**面向 AI 代理的企业语义注册中心：发现业务能力与契约**

开源注册中心，帮助 AI 代理和应用按功能语义查找服务：提供方在启动时以 Native、OpenAPI、MCP 或 A2A 描述注册，系统用确定性 English-3 匹配器将能力、输入输出与目录概念关联，经人工审核后发布；消费方可搜索能力并读取调用契约。配套 Java/Python/TypeScript SDK 与 Studio 管理界面。面向需要跨应用与代理语义互操作的企业。可选 AI 富集默认关闭；发现过程本身不需要语言模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 Native/OpenAPI/MCP/A2A 四种描述格式注册（L12、L65）
- 确定性 English-3 匹配器做语义关联，发现不需语言模型（L78、L166）
- 人工审核发布流程与权限分离的安全治理（L81-84、L196）
- Java/Python/TypeScript 三种 SDK，REST 与 MCP 搜索（L107-111）

## 适用场景

- 让维护类代理查找并核验覆盖其所需时间范围与单位的数据能力
- 为不同团队开发的代理建立共享的业务概念目录
- 在注册中心中梳理跨系统的业务能力与语义债务

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L9: Karabakom is an open-source registry that helps AI agents and applications find
> L111: All three consumer SDKs support REST and MCP searches. The optional Python agent example
> L166: and requires no language model.

## 星数曲线

```mermaid
xychart-beta
    title "Massimiliano81/karabakom 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2026-12-31 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d7bb7a3b7e9d` · [字段定义](../../DATASET.md)*
