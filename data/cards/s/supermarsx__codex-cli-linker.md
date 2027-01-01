# supermarsx/codex-cli-linker

⭐ 13 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/supermarsx/codex-cli-linker) · [官网](https://supermarsx.github.io/codex-cli-linker/) · 个人维护

**为 Codex CLI 生成第三方模型服务器配置的命令行工具**

Codex CLI Linker 是一个 CLI 工具，为用户自控的兼容模型服务器（如 LM Studio、Ollama）生成 Codex CLI 配置文件。可发现本地端点并生成配置，但本身不启动 Codex，也不改造不兼容的 API。提供 Homebrew、Scoop、pipx、uv、APT/DNF 安装包及 x64/ARM64 原生可执行文件；DEB/RPM 依赖系统 Python 3.11+；支持 --dry-run 预览，PyPI 上的 0.2.0 为历史版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 为自控的兼容模型服务器生成 Codex CLI 配置
- 可发现本地端点并生成配置，支持 --dry-run 预览
- 多平台安装：Homebrew/Scoop/pipx/uv/APT/DNF 与原生可执行文件

## 适用场景

- 让 Codex CLI 连接本地运行的 LM Studio 或 Ollama 服务
- 为自建 OpenAI 兼容 API 服务器生成 Codex 配置
- 在多平台命令行环境下安装配置生成工具

## 场景标签

 · 领域:开发工具/LLM 基础设施

## 证据(README 行号)

> L5: Create a Codex CLI configuration for a compatible model server you control. Linker can discover local endpoints and 
> L28: 1. Start a compatible server, such as LM Studio or Ollama.

## 星数曲线

```mermaid
xychart-beta
    title "supermarsx/codex-cli-linker 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `0e29a3917499` · [字段定义](../../DATASET.md)*
