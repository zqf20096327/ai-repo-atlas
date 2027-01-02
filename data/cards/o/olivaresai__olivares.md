# olivaresai/olivares

⭐ 26 · Go · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/olivaresai/olivares) · [官网](https://olivares.ai) · 组织维护 · 中文 README

**自托管 Linux AI 服务器：浏览器里统一运行多种官方 AI 编码工具与本地模型**

在用户自有的 Linux 服务器上一次性安装，团队成员从浏览器使用官方 AI 编码工具（Claude Code、Codex、Cursor CLI 等十余种）与本地模型；每个会话由 namespaces、seccomp、Landlock 隔离，API key 保存在服务器并为每个会话发放独立令牌，操作记录写入可验证的签名账册，提供浏览器审批与一键停止。提供一键脚本、各发行版软件包、Docker 镜像、WSL2、Homebrew 及整机镜像多种安装方式。Community 版 AGPL-3.0 免费、不限人数，另有按月付费的 Engineer/Business/Enterprise 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 十余种官方 AI 编码工具原样安装、各自账户，浏览器统一访问
- 每个会话以 namespaces、seccomp、Landlock 隔离，密钥封存于服务器
- 签名审计账册，可用 olivares audit verify 校验
- 本地模型支持 Ollama、vLLM、llama.cpp、LM Studio

## 适用场景

- 给团队或公司统一部署一套自托管的 AI 编码工具入口
- 在受限隔离环境中让 agent 会话访问代码与终端
- 需要审批流与签名审计记录的 AI 使用治理
- 在离线/内网环境运行 AI 工具（air-gapped 安装）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: **Your own AI server.** Install it once on Linux, and everyone works with the official AI tools and your local model
> L159: - **Your keys and your models.** An API key stays on the server, and each session gets a token of its own. Local m
> L163: - **You decide.** Approve what matters from the browser, stop every session with one switch, and check the signed 

## 星数曲线

```mermaid
xychart-beta
    title "olivaresai/olivares 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-22", "2026-12-24", "2027-01-02"]
    y-axis "stars" 21 --> 27
    line [22, 23, 24, 25, 26, 26]
```

2026-12-04 22 → 2027-01-02 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `eaecaed62fce` · [字段定义](../../DATASET.md)*
