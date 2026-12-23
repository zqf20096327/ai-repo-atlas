# Kihara777/NixKits

⭐ 29 · Nix · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/Kihara777/NixKits) · 个人维护 · 中文 README

**面向 AI 编码助手的 Nix/NixOS 软件、补丁与技能合集**

NixKits 是一个 Nix flake 仓库，提供四类内容：软件包（B 站 CLI、MCP Server、编码代理、包管理器等）、DSH 插件、NixOS 补丁（overlay 形式）、以及面向 AI 编码助手的中文 SKILL.md 技能集。通过 flake input 引入，二进制缓存经 cachix 分发；提供 nix develop 开发环境和技能安装器。技能主要面向中文用户和中国开源模型编写，Claude Code 已从安装目标中移除。部分包（codewhale、godot-ai、rea）限 Linux 平台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 Nix flake 提供软件包、DSH 插件、NixOS 模块与补丁的声明式安装
- 十余个供 AI 编码助手使用的中文 SKILL.md 技能（打包、更新检查、上游贡献等）
- DSH 插件索引接入发现页，bundle 可直接安装
- Agent 预设模式（NixOS 模式/狐莉模式等）随包分发

## 适用场景

- 用 Nix 声明式安装 AI 编码代理与 MCP 工具
- 为 AI 编码助手加载 NixOS 打包与维护技能
- 为 NixOS 设备应用 ASUS 相关补丁与 ComfyUI ROCm 集成

## 场景标签

`编码 Agent` `图像生成` · 领域:编码与开发

## 证据(README 行号)

> L7: NixKits — 软件、补丁、NixOS 模块与 AI 编码助手的技能合集。
> L92: 供 AI 编码助手使用的技能：
> L94: > 本项目的技能主要面向中文用户和中国开源模型，所有 SKILL.md 均使用中文编写。

## 星数曲线

```mermaid
xychart-beta
    title "Kihara777/NixKits 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-18", "2026-12-23"]
    y-axis "stars" 28 --> 31
    line [29, 30, 29, 29]
```

2026-11-24 29 → 2026-12-23 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `146f0507da4a` · [字段定义](../../DATASET.md)*
