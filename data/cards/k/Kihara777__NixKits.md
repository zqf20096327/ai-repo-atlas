# Kihara777/NixKits

⭐ 29 · Nix · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Kihara777/NixKits) · 个人维护 · 中文 README

**为 Nix/NixOS 用户提供软件包、补丁与 AI 编码助手技能的合集仓库**

以 Nix flake 形式组织的合集：收录 B 站 CLI、MCP Server、终端编码代理等软件包，提供 asusctl 与 ComfyUI ROCm 等 overlay 补丁、DSH 插件与 NixOS/狐莉/新闻三要素三种 Agent 预设模式，以及 16 个面向 AI 编码助手的中文 SKILL.md 技能（含 flake 更新检查、上游贡献审计、NixOS 运维等）。提供 nix develop 即用开发环境与二进制缓存声明。技能主要面向中文用户和中国开源模型；补丁为 overlay 形式、不进入二进制缓存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 flake input 一行声明接入，含自动声明的二进制缓存
- 提供 DSH 插件（NixOS shell 整合、API 余额、Gemini 多模态委派）与三种 Agent 预设模式
- 16 个中文编写的 AI 编码助手技能，覆盖 Nix 打包、上游贡献、NixOS 运维
- overlay 补丁集：ComfyUI ROCm 集成、asusd 供电档位与温度看门狗

## 适用场景

- 在 NixOS 上声明式安装 AI 编码工具与 MCP Server
- 让 AI 编码助手按技能完成 flake 升级与 nixpkgs 上游贡献
- 为华硕 Linux 设备套用供电档位与散热补丁
- 维护者按技能规范撰写文档与维护日志

## 场景标签

`编码 Agent` `图像生成` · 领域:编码与开发

## 证据(README 行号)

> L7: NixKits — 软件、补丁、NixOS 模块与 AI 编码助手的技能合集。
> L92: 供 AI 编码助手使用的技能：
> L94: > 本项目的技能主要面向中文用户和中国开源模型，所有 SKILL.md 均使用中文编写。

## 星数曲线

```mermaid
xychart-beta
    title "Kihara777/NixKits 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-18", "2026-12-25"]
    y-axis "stars" 28 --> 31
    line [30, 29, 29]
```

2026-11-26 30 → 2026-12-25 29（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `fce3a9a0d430` · [字段定义](../../DATASET.md)*
