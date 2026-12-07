# pelotech/smolbento

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/pelotech/smolbento) · 组织维护

**在 smolvm microVM 中运行编码 agent 的沙箱命令行工具**

用 Rust 实现的沙箱工具，兼容 Docker Sandboxes（sbx）的命令行与 kit 规范，以单二进制 `bento` 运行，无守护进程、宿主机无需 Docker。每个 agent 运行在独立内核的 microVM 中；密钥经出口代理仅在到指定服务的 HTTPS 请求中注入，agent 只见占位符；每个沙箱附带在 VM 外执行的网络策略（balanced/deny-all/allow-all 及自定义规则）。内置 claude、codex、copilot 等 agent kit，支持任意 sbx kit 与 docker/git-signing/nix 等附加 kit。通过 Homebrew 安装，macOS (Apple Silicon) 与 Linux (x86_64/arm64) 可用，Linux 需 /dev/kvm。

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

- 每个沙箱独立内核的 microVM 隔离，宿主机无需 Docker 与守护进程
- 密钥以占位符呈现给 agent，出口进程仅在指定服务的 HTTPS 请求中注入真实值
- VM 外强制执行的每沙箱网络策略与 `bento policy log` 请求日志
- 内置 10 个 sbx 兼容 agent kit，并支持 docker/git-signing/nix 附加 kit

## 适用场景

- 在隔离环境中运行 Claude Code 等编码 agent 处理本地仓库
- 限制 agent 的网络出口并保护 API 密钥不被泄漏或提示注入
- 在沙箱内提供独立 Docker engine、Nix 或 git 签名能力

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Run coding agents in smolvm microVMs, with the command
> L15: smolbento follows both. Both run each agent in its own microVM, and neither needs Docker Engine on
> L36: - **Network:** each sandbox gets a policy (`balanced`, `deny-all` or `allow-all`, plus your rules),

## 星数曲线

```mermaid
xychart-beta
    title "pelotech/smolbento 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-07"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-07 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `4b0762ec40da` · [字段定义](../../DATASET.md)*
