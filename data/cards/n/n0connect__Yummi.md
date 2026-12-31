# n0connect/Yummi

⭐ 14 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/n0connect/Yummi) · 个人维护

**给红队/渗透测试人员：自然语言驱动的自主渗透测试平台**

Yummi 将自然语言目标转化为带工具取证记录的安全工作流，驱动一个 Kali Linux 沙箱工作台（含 MCP 工具、渗透技能与子 agent），并由独立 Rust 网关在模型之外通过 nftables 强制 fail-closed 包级网络策略。架构含五个组件：Go 编排器、Rust 网关、Kali 沙箱、docker-proxy 代理与 React Web UI（端口 3000）。支持本地模型（Ollama）或 OpenRouter/OpenAI 兼容云端推理，提供 Docker Compose 部署、出口流量四模式控制、SHA-256 防篡改审计链与多格式报告生成。仅支持 Linux/macOS/WSL2 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- fail-closed Rust 网关通过 nftables 强制包级网络策略，AI 不管理防火墙
- Kali 沙箱 MCP 工具目录：渗透工具、Chromium 自动化、tmux 终端、沙箱内网络研究
- 本地模型（gpt-oss/qwen3 via Ollama）与 OpenRouter/OpenAI 兼容云端端点可选
- 证据规则：finding 仅在成功命令输出中存在引用时标记 verified

## 适用场景

- 用一句话目标启动自主渗透测试或 CTF 任务
- 需要严格出口管控的隔离红队演练环境
- 从代理流量生成 HackerOne/Bugcrowd 格式报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L21: Yummi translates natural language into security workflows with recorded tool evidence while enforcing strict operat
> L43: - **Agent Engine** — CloudWeGo's Eino ADK with native tool calling, for local models and optional configured OpenAI
> L64: 1. **orchestrator (Go)** — AI conductor, agent engine, execution store, and REST/WebSocket API.

## 星数曲线

```mermaid
xychart-beta
    title "n0connect/Yummi 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-22", "2026-12-31"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-02 13 → 2026-12-31 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a1b90697ef29` · [字段定义](../../DATASET.md)*
