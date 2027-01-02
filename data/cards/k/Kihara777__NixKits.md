# Kihara777/NixKits

⭐ 28 · Nix · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Kihara777/NixKits) · 个人维护 · 中文 README

**为 Nix/NixOS 用户提供 AI 编码工具打包、模块与中文技能的合集**

以 Nix flake 形式组织的合集仓库，包含四类内容：软件包（如 B 站 CLI、多个 MCP Server、终端编码代理、Nix 格式化器）、DSH 插件与 Agent 预设（NixOS 模式、狐莉模式等）、nixpkgs overlay 补丁（asusctl 修补、ComfyUI ROCm 集成等），以及供 AI 编码助手使用的中文 SKILL.md 技能集（flake 更新检查、打包、上游贡献审计等）。通过 flake input 引入，提供二进制缓存声明与 nix develop 开发环境；技能面向中文用户与中国开源模型编写。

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

- flake input 一行引入，声明二进制缓存（cachix）
- 收录多个 MCP Server（Blender、Godot、逆向工程 CLI rea）
- 提供 dsh 插件索引（format 1 JSON）与 Agent 预设分发机制
- 18 个中文编写的 AI 编码助手技能，含 NixOS 维护与 llama.cpp 调优

## 适用场景

- 在 NixOS 上声明式安装 AI 编码工具与 MCP Server
- 给 AI 编码助手安装 Nix 打包/维护类中文技能
- 为 AI 代理预设 NixOS 专用会话模式
- 用 ROCm 补丁在 AMD GPU 上运行 ComfyUI

## 场景标签

`编码 Agent` `图像生成` · 领域:编码与开发

## 证据(README 行号)

> L7: NixKits — 软件、补丁、NixOS 模块与 AI 编码助手的技能合集。
> L93: 供 AI 编码助手使用的技能：
> L27: |bili-agent|为 AI 代理设计的 B 站 CLI（`bili`：每条命令一个 JSON、零交互）|docs/zh/bili-agent.md|

## 星数曲线

```mermaid
xychart-beta
    title "Kihara777/NixKits 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-18", "2027-01-01", "2027-01-02"]
    y-axis "stars" 27 --> 31
    line [30, 29, 28, 28]
```

2026-12-03 30 → 2027-01-02 28（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `57ca7d3ce73e` · [字段定义](../../DATASET.md)*
