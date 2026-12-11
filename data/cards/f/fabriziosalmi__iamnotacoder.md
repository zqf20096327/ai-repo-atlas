# fabriziosalmi/iamnotacoder

⭐ 35 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/fabriziosalmi/iamnotacoder) · 个人维护

**面向开发者的 LLM 驱动 Python 代码优化与生成工具集**

以 LLM 为核心的 Python 代码工具套件：optimizer（iamnotacoder.py）对现有代码做风格改进、问题检测修复，并生成与执行单元测试（pytest），随后自动完成克隆、分支、提交与 GitHub PR（支持安全 fork）。集成 Black/isort/Pylint/Flake8/Mypy 静态分析工具链，支持 TOML 配置、dry-run、本地提交模式与自定义提示词。经 OpenAI 兼容 API 支持 OpenAI 模型与 LM Studio 等本地模型。另含 GitHub 仓库筛选器 scraper、批量执行器 process，以及从自然语言描述生成基础应用的 create_app_from_scratch.py。README 自述为实验性工具，要求使用前审查生成代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- LLM 重构、静态分析（Black/isort/Pylint/Flake8/Mypy）与 pytest 测试生成执行的组合流水线
- GitHub 集成：克隆、分支、fork、提交、PR 自动化
- 经 OpenAI 兼容 API 支持本地 LLM（如 LM Studio），默认模型 qwen2.5-coder-14b-instruct-mlx
- 配套 scraper.py 批量发现 GitHub 仓库并由 process.py 编排批量优化

## 适用场景

- 批量改进 GitHub 上 Python 仓库的代码质量并自动提交 PR
- 为现有 Python 模块生成单元测试并检查覆盖率
- 用自然语言描述快速生成原型应用
- 在本地 LLM 环境下离线执行代码优化流程

## 场景标签

`代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: iamnotacoder is a powerful toolkit, fueled by Large Language Models (LLMs), that automates the process of improving
> L14: * **`iamnotacoder.py` (The Optimizer 🛠️):** Your primary tool for enhancing existing Python code within GitHub repo
> L136: * `--llm-model` (`-m`): 🧠 The LLM model to use (default: `qwen2.5-coder-14b-instruct-mlx`). Supports both OpenAI a

## 星数曲线

```mermaid
xychart-beta
    title "fabriziosalmi/iamnotacoder 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-12-10", "2026-12-11"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-12 34 → 2026-12-11 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `3fcc12d16125` · [字段定义](../../DATASET.md)*
