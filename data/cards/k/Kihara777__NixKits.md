# Kihara777/NixKits

⭐ 29 · Nix · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/Kihara777/NixKits) · 个人维护 · 中文 README

**Nix/NixOS 用户与 AI 编码助手的软件、补丁与技能合集**

一个 Nix flake 仓库，聚合软件包（B 站 CLI、MCP Server、终端编码代理等）、NixOS 模块、DSH 插件与 Agent 预设、系统补丁及面向 AI 编码助手的 SKILL.md 技能集。通过 flake input 声明式接入，提供二进制缓存与 nix develop 开发环境。技能主要面向中文用户与中国开源模型；补丁部分为 overlay、不在二进制缓存中，个别包限定 Linux 平台。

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

- 以 Nix flake 形式提供软件、补丁、NixOS 模块的声明式安装
- 收录多个 MCP Server（Blender、Godot、逆向工程 CLI）与终端编码代理
- 提供十余个面向 AI 编码助手的中文 SKILL.md 技能
- 经 nixConfig 自动声明二进制缓存，并提供 nix develop 即用环境

## 适用场景

- 在 NixOS 上声明式安装 AI 编码工具与 MCP 服务
- 为 AI 编码助手安装 Nix 打包与维护相关技能
- 为 asusctl、ComfyUI 等上游包应用定制补丁

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: NixKits — 软件、补丁、NixOS 模块与 AI 编码助手的技能合集。
> L92: 供 AI 编码助手使用的技能：
> L94: > 本项目的技能主要面向中文用户和中国开源模型，所有 SKILL.md 均使用中文编写。

## 星数曲线

```mermaid
xychart-beta
    title "Kihara777/NixKits 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-18", "2026-12-27"]
    y-axis "stars" 28 --> 31
    line [30, 29, 29]
```

2026-11-28 30 → 2026-12-27 29（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c5edcf27b9ad` · [字段定义](../../DATASET.md)*
