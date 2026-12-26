# Kihara777/NixKits

⭐ 29 · Nix · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/Kihara777/NixKits) · 个人维护 · 中文 README

**面向 Nix/NixOS 用户的软件、补丁与 AI 编码助手技能合集**

以 Nix flake 形式组织的合集，包含四类内容：软件包（B 站 CLI、MCP Server、编码代理、格式化器等）、DSH 插件（NixOS 场景执行器、API 余额展示、Gemini 委派）、Agent 预设模式（NixOS/狐莉/新闻三要素），以及 18 个面向 AI 编码助手的中文 SKILL.md 技能（打包、上游贡献、更新检查、文档撰写等）。通过 flake input 引入，含二进制缓存与 nix develop 开发环境。作者声明技能主要面向中文用户和中国开源模型；Claude Code 安装目标已被移除。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 Nix flake 提供软件包、overlay 补丁、DSH 插件与 Agent 预设
- 18 个面向 AI 编码助手的中文 SKILL.md 技能（nix 打包/上游贡献/更新检查等）
- DSH 插件经 format 1 索引接入 DSH 发现页，可作 bundle 安装
- 提供 nix develop 即用开发环境与 cachix 二进制缓存

## 适用场景

- 在 NixOS 上声明式安装 MCP Server、编码代理等工具
- 为 AI 编码助手添加 Nix 打包与上游贡献相关技能
- 为 DSH 配置 NixOS 场景的 Agent 预设与插件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: NixKits — 软件、补丁、NixOS 模块与 AI 编码助手的技能合集。
> L90: ## 技能
> L92: 供 AI 编码助手使用的技能：

## 星数曲线

```mermaid
xychart-beta
    title "Kihara777/NixKits 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-18", "2026-12-26"]
    y-axis "stars" 28 --> 31
    line [30, 29, 29]
```

2026-11-27 30 → 2026-12-26 29（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6486c8d3506a` · [字段定义](../../DATASET.md)*
