# GeneralSubhra/openaunt

⭐ 3 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/GeneralSubhra/openaunt) · 个人维护

**本地运行的 AI 代码审查与安全扫描工具**

以 CLI、本地 dashboard 和 GitHub Action 三种形式提供的代码审查与安全扫描工具：内置扫描器无需 API key 即可检查泄露密钥、静态分析风险代码、依赖漏洞（OSV.dev 或本地数据库）、基础设施文件、密码学清单、SBOM/CBOM 导出、复杂度与死代码等。AI 审查部分默认使用 Claude（需 Anthropic key），可选其他 provider 包括本机 Ollama，每条 AI 发现会二次复核。不修改代码，修复以 diff 形式呈现，无遥测，仅 AI 功能将代码发送给模型 provider。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置扫描器无需 API key：密钥泄露、35 条静态分析规则、依赖漏洞、SBOM 导出
- AI 代码审查默认 Claude，可切换本机 Ollama 等其他 provider
- 每条 AI 发现经模型二次复核后才展示
- 提供 GitHub Action、本地 dashboard（端口 4319）与 CLI 三种使用方式

## 适用场景

- 在本地离线扫描仓库中的泄露密钥与漏洞依赖
- 用 AI 审查未提交的改动或整个仓库
- 通过 GitHub Action 在 PR 上自动审查
- 导出 CycloneDX 格式的 SBOM/CBOM 清单

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5:  Open-source AI code review and security scanning that runs on your own machine.
> L25: - **AI review when you want it.** A model reviews your changes, a pull request or the whole repository with your ow
> L109: - **AI review** (command line, Action, dashboard). The model reads changes or whole files, looks for bugs and for 

## 星数曲线

```mermaid
xychart-beta
    title "GeneralSubhra/openaunt 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `28ae078ffb4b` · [字段定义](../../DATASET.md)*
