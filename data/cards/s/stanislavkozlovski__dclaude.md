# stanislavkozlovski/dclaude

⭐ 16 · Python · 推送 2026-12-24 · [GitHub](https://github.com/stanislavkozlovski/dclaude) · 个人维护

**在 Docker 容器中全自主权限运行 Claude Code 与 Codex 的封装器**

提供两个 Docker 封装脚本：dclaude 包装 Claude Code，dcodex 包装 OpenAI Codex，在容器中运行编码 CLI 并将当前仓库 bind-mount 进容器，改动实时反映到宿主目录，解决逐条命令人工审批打断流程的问题。支持只读挂载配置（如 ~/Desktop）、路径无缝映射、认证与缓存跨运行持久化、SSH agent 转发（--ssh）、镜像保留与磁盘清理（--space）。默认不挂载 docker.sock、不复制私钥。适用于受信任仓库；容器预装 Python 与 Node，其他语言需自行扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仓库目录 bind-mount 进容器，改动实时同步宿主
- 只读挂载配置与 SSH agent 转发（不复制私钥）
- 认证/缓存持久化，路径无缝映射
- --space 镜像保留策略管理 Docker 磁盘占用

## 适用场景

- 在隔离容器中免审批自主运行编码 agent
- 限制 agent 对宿主文件系统的写入范围
- 在容器内通过 SSH 进行 git push

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L61: This repo ships two simple, thin Docker wrappers:
> L63: - `dclaude` - a wrapper on top of Claude Code
> L66: When ran from a folder, `dclaude` runs the coding CLI inside a docker container with the folder bind-mounted. Any c

## 星数曲线

```mermaid
xychart-beta
    title "stanislavkozlovski/dclaude 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-11-29 16 → 2026-12-28 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1b253565814f` · [字段定义](../../DATASET.md)*
