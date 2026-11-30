# trustabl/agent-dashboard

⭐ 66 · TypeScript · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/trustabl/agent-dashboard) · [官网](https://www.trustabl.ai) · 组织维护

**本地单用户 Web UI：为 agent 仓库运行可靠性扫描、技能生成与网络访问探测**

本地运行的仪表盘，封装 Trustabl 的三个开源 CLI（Analyzer、Forge、Probe），通过 make run 从 GitHub releases 下载并校验 SHA-256 后统一调用。功能覆盖 agent 可靠性扫描、SKILL.md 技能生成与网络访问探测，输出 SARIF/JSON 等工件并提供 Copy CLI 复制对应终端命令。仅绑定 127.0.0.1，无登录与组织模型；源码留在本机，仅 Probe 将工具源码发送到用户配置的 LLM endpoint。需要 Node.js 22.13+，Probe 另需 Docker（或 OpenShell）与 OpenAI 兼容 endpoint。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 封装 Analyzer/Forge/Probe 三个 CLI，无需分别安装，make run 下载并校验 SHA-256（tools.lock.json）
- 仅监听 127.0.0.1，无登录，源码留在本机
- 支持 OpenAI 兼容 endpoint（如 Ollama 本地模型）或云模型环境变量 key
- 状态集中在 ~/.agent-dashboard，提供 make wipe 一键清除

## 适用场景

- 对本地的 agent 代码仓库做可靠性扫描并按严重度查看发现
- 为 agent 仓库生成 SKILL.md 技能文件
- 用本地模型（Ollama）探测 agent 的网络访问策略

## 场景标签

 · 领域:开发工具/Agent 基础设施

## 证据(README 行号)

> L15: Agent dashboard runs reliability scans, skills and network access probes on your
> L17: **Analyzer**, **Forge** and **Probe**, so you don't have to install any of them.
> L25: |Forge|agent-reliability-analyzer|`trustabl forge`, `trustabl forge check`|

## 星数曲线

```mermaid
xychart-beta
    title "trustabl/agent-dashboard 星数(近 9 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-26", "2026-11-27", "2026-11-30"]
    y-axis "stars" 7 --> 72
    line [12, 15, 57, 60, 61, 62, 67, 66, 66]
```

2026-11-01 12 → 2026-11-30 66（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d6aedbd8edf4` · [字段定义](../../DATASET.md)*
