# intel/aipc-devkit-install

⭐ 50 · PowerShell · MIT · 推送 2026-11-10 · [GitHub](https://github.com/intel/aipc-devkit-install) · [官网](https://www.intel.com/content/www/us/en/ai-pc/overview.html) · 组织维护

**为开发者在 Intel AI PC 上一键搭建开发环境的安装器**

Intel 维护的统一安装器，用于在 Windows 与 Linux 上部署 Intel AI PC 开发环境，覆盖开发工具（VS Code、Python 3.12、CMake、Git、uv、Vulkan SDK 等）、驱动与推理运行时（OpenVINO、Ollama、Foundry Local）。特性包括依赖感知的安装顺序、组件追踪与卸载、日志排障。OVMS 与 Hermes agent skills 为独立能力，不随主安装流程安装，后者仅限 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Windows/Linux 统一安装框架，依赖感知的安装顺序
- 组件追踪与卸载工作流
- Linux 流程含 Intel GPU/NPU 驱动与 OpenVINO GenAI 配置
- 附带 Hermes agent skills 可安装/校验 Dev Kit 并接入本地推理

## 适用场景

- 为 Intel AI PC 准备开发者机器的完整工具链
- 为工作坊和活动批量统一环境配置
- 本地运行 LLM 工作流前配置 Ollama 与 OpenVINO

## 场景标签

 · 领域:开发工具/环境配置

## 证据(README 行号)

> L9: The AI PC Application Installer provides a unified way to set up Intel AI PC development environments for developers
> L14: - Install and configure required development tools and runtimes
> L20: - Unified installer framework for Windows and Linux setup flows

## 星数曲线

```mermaid
xychart-beta
    title "intel/aipc-devkit-install 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-09", "2026-12-19", "2026-12-22"]
    y-axis "stars" 47 --> 51
    line [48, 49, 50, 50]
```

2026-11-23 48 → 2026-12-22 50（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `2116d20929bd` · [字段定义](../../DATASET.md)*
