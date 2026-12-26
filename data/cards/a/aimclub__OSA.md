# aimclub/OSA

⭐ 154 · Python · BSD-3-Clause · 推送 2026-12-21 · [GitHub](https://github.com/aimclub/OSA) · [官网](https://aimclub.github.io/OSA/) · 组织维护 · 中文 README

**用 LLM agent 自动改进开源科研仓库质量的工具**

OSA（Open-Source-Advisor）是面向科研开源项目的 LLM 工具，自动生成 README、Python docstring 文档与 CI/CD 工作流，并对仓库给出建议与形式化质量评分。它会克隆仓库、建分支、提交修改并创建 pull request。支持 OpenAI 兼容 API、本地 Ollama、GigaChat、VseGPT 等多种提供方，也可使用 ITMO 服务器托管的 osa_bot。另含论文声明提取与仓库验证模式，需 Python 3.11+ 与 Git token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动生成 README、文档与可定制 CI/CD 工作流
- 克隆仓库、建分支、提交并创建 pull request
- 支持 OpenAI 兼容端点、Ollama、GigaChat、VseGPT、订阅式 Host 提供方
- 论文声明提取与验证及仓库质量评分模式

## 适用场景

- 为基于论文的科研项目自动生成结构化 README
- 批量检查科研仓库是否具备 README、license 等基本要素
- 为 Python 仓库一键生成单元测试、格式化、PyPI 发布等 CI 流水线
- 用本地模型离线分析仓库并生成建议

## 场景标签

`科研工具` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L22: OSA (Open-Source-Advisor) is a LLM-based tool for improving the quality of scientific open source projects and help
> L45: 4. **Various LLMs**: Use OSA with an LLM accessible via API (e.g., OpenAI, VseGPT, Ollama), a local server, or try
> L158: python -m osa_tool.run -r {repository} [--api {api}] [--base-url {base_url}] [--model {model_name}] [--attachment 

## 星数曲线

```mermaid
xychart-beta
    title "aimclub/OSA 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-13", "2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 151 --> 155
    line [152, 153, 152, 153, 154, 154]
```

2026-11-27 152 → 2026-12-26 154（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4bdf75bc00b0` · [字段定义](../../DATASET.md)*
