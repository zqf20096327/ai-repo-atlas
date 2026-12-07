# trustabl/agent-dashboard

⭐ 67 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/trustabl/agent-dashboard) · [官网](https://www.trustabl.ai) · 组织维护

**本地单用户 Web 面板：对 agent 仓库做可靠性扫描与探针**

将 Trustabl 的开源工具 Analyzer、Forge 与 Probe 封装为单个本地 Web UI，用于在自己的 agent 代码仓库上运行可靠性扫描、技能生成与网络访问探针。仅监听 127.0.0.1，无登录与用户/组织模型；通过 npx 或源码运行，按 tools.lock.json 校验固定版本 CLI 的 SHA-256。Probe 需额外安装 Docker 与一个 OpenAI 兼容 LLM 端点；源代码留在本机，Probe 仅向所配置的 LLM 端点发送工具源码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 封装 analyzer、forge、probe 三个 CLI，无需分别安装
- 固定版本 CLI 下载并经 SHA-256 校验（tools.lock.json）
- 仅监听 127.0.0.1，密钥不入库，源代码留在本机
- 支持 Ollama 本地模型作为 OpenAI 兼容端点

## 适用场景

- 在自己的 agent 仓库上运行可靠性扫描并查看按严重度分级的结果
- 用本地模型运行网络访问探针
- 生成 SKILL.md 技能文件并复制等价 CLI 命令到终端

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L16: Agent dashboard runs reliability scans, skills and network access probes on your
> L26: |Forge|agent-reliability-analyzer|`trustabl forge`, `trustabl forge check`|

## 星数曲线

```mermaid
xychart-beta
    title "trustabl/agent-dashboard 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-26", "2026-11-27", "2026-12-06", "2026-12-07"]
    y-axis "stars" 10 --> 72
    line [15, 57, 60, 61, 62, 67, 66, 67, 67]
```

2026-11-02 15 → 2026-12-07 67（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `54e3eff73bdd` · [字段定义](../../DATASET.md)*
