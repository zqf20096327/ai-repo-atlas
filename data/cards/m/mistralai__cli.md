# mistralai/cli

⭐ 10 · Shell · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/mistralai/cli) · 组织维护

**Mistral 官方命令行工具的编译版发布与安装仓库**

本仓库只托管 mistral CLI 的编译二进制发布资产，源码位于 mistralai/dashboard monorepo，发布由其自动构建。README 覆盖安装（curl 安装脚本，自动校验 SHA-256、可选安装 bun）、升级与版本回滚、bash/zsh/fish 补全配置、支持平台表、macOS 27 代码签名问题修复、下载校验方法、遥测数据说明与退出方式，以及完整的卸载流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单条 curl 安装脚本，自动检测平台并校验 SHA-256
- 支持版本固定（MISTRAL_VERSION）与自定义安装目录
- 提供 bash/zsh/fish shell 补全脚本生成
- 遥测可通过 DO_NOT_TRACK 等三种方式退出

## 适用场景

- 安装或升级 mistral 命令行工具到 macOS 或 Linux
- 在 CI 或 coding agent 中以环境变量控制 bun 安装行为
- 校验下载二进制的完整性或手动修复签名问题

## 场景标签

 · 领域:开发者工具/CLI

## 证据(README 行号)

> L1: # mistral CLI
> L5: This repository (`mistralai/cli`) hosts the compiled release assets only. The
> L6: source lives in the `mistralai/dashboard` monorepo under `ts/cli/mistral`, and

## 星数曲线

```mermaid
xychart-beta
    title "mistralai/cli 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ee9fd4ba2f5c` · [字段定义](../../DATASET.md)*
