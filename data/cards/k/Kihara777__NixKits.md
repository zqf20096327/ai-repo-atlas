# Kihara777/NixKits

⭐ 29 · Nix · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/Kihara777/NixKits) · 个人维护 · 中文 README

**Nix/NixOS 用户集成软件包、补丁与 AI 编码助手技能的合集**

以 Nix flake 形式组织的合集：收录十余个软件包（B 站 CLI、MCP Server、DeepSeek 终端编码代理、逆向工程 CLI 等）、DSH 插件与 Agent 预设、ASUS/ComfyUI/交叉编译等 nixpkgs overlay 补丁，以及十余个面向 AI 编码助手的中文 SKILL.md 技能（flake 更新检查、上游贡献审计、Nix 打包等）。通过 flake input 引入并声明二进制缓存，提供 nix develop 即用开发环境。技能主要面向中文用户与中国开源模型；Claude Code 已从技能安装目标移除。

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

- Nix flake 一站式引入软件包、DSH 插件与 Agent 预设（NixOS 模式/狐莉模式等）
- 独立 overlay 补丁：ComfyUI ROCm 集成、asusd 温度看门狗、交叉编译修复等
- 14 个中文 SKILL.md 技能：flake 升级检查、nixpkgs 上游审计、NixOS 配置恢复、llama.cpp 调优等
- nix develop 即用开发环境（opencode、ruyi 多通道）

## 适用场景

- 声明式安装 B 站 CLI、MCP Server、DeepSeek 编码代理等工具到 NixOS
- 为 AI 编码助手装载 Nix 打包与上游贡献工作流技能
- 用 overlay 补丁解决 ComfyUI ROCm、ASUS 平台档位等硬件适配问题

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: NixKits — 软件、补丁、NixOS 模块与 AI 编码助手的技能合集。
> L89: 供 AI 编码助手使用的技能：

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bb559433d2b6` · [字段定义](../../DATASET.md)*
