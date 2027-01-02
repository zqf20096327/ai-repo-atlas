# jpe-nix/nix-ai

⭐ 14 · Nix · MIT · 推送 2026-12-31 · [GitHub](https://github.com/jpe-nix/nix-ai) · [官网](https://docs.jacobpevans.com/nix/nix-ai) · 个人维护

**用 Nix 声明式管理 AI 编码工具链的 home-manager 模块**

以 Nix flake 形式提供的 home-manager 模块，将 Claude Code、Antigravity、GitHub Copilot、OpenAI Codex、Qwen Code 等 AI 编码 CLI 的插件、hooks、权限与规则配置声明为代码，并把同一份 MCP 服务器目录（GitHub、Terraform、Context7、filesystem、memory 等）分发到各 agent。一条命令即可在不同机器上重建相同配置；默认全量预配置，部分非可信 CLI 需显式开关启用。macOS 另经 MLX 提供本地 Apple Silicon 推理驻留服务，并附 Orca 桌面应用与 orca-server 的打包。前提是已安装 Nix（flakes）与 home-manager。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一套 flake 声明 Claude Code/Copilot/Codex/Qwen Code 等多 agent 配置并跨机复现
- 统一 MCP 服务器目录扇出到所有 agent
- 导出按工具拆分的子模块（claude/codex/mcp 等）与 CI 用纯 JSON 导出
- macOS 经 mlx_lm.server 提供 launchd 集成的本地推理驻留

## 适用场景

- 在多台机器间以代码方式同步我的 AI 编码工具配置
- 给团队统一分发 MCP 服务器目录与 agent 权限规则
- 在 Mac 上声明式启用本地 MLX 模型推理

## 场景标签

 · 领域:开发工具/环境配置管理

## 证据(README 行号)

> L8: ## Your AI coding toolkit, declared once. Reproduced everywhere
> L64: nix-ai exports home-manager modules
> L25: |**MCP Servers**|One catalog (GitHub, Terraform, Context7, filesystem, memory, …) fanned out to every agent|

## 星数曲线

```mermaid
xychart-beta
    title "jpe-nix/nix-ai 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-12", "2027-01-02"]
    y-axis "stars" 11 --> 15
    line [12, 14, 14]
```

2026-12-04 12 → 2027-01-02 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a26a06898fbc` · [字段定义](../../DATASET.md)*
