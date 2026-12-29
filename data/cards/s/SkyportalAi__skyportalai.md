# SkyportalAi/skyportalai

⭐ 13 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/SkyportalAi/skyportalai) · [官网](https://skyportal.ai) · 组织维护

**GPU 服务器与 K8s 集群的 AI 运维问答 SDK/CLI**

面向运维 GPU 服务器与 Kubernetes 集群的命令行客户端、Python SDK 与集群内 agent：通过 SSH 或 kubeconfig 连接主机，按计划采集指标，用户以自然语言提问，agent SARA 读取指标并执行命令给出诊断。变更类命令需审批，支持 scope 白名单、always-allow 规则文件与只读模式。模型在 Skyportal 服务端运行，本包为 MIT 许可的接入端。SARA 仅在提问时工作，不发送告警。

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

- 自然语言查询 GPU/集群状态并可执行获批命令
- 命令审批机制：scope 白名单、always-allow 前缀规则、只读环境不绕过
- Python SDK 支持自动化调查，CLI 提供稳定 JSON 输出用于脚本与 CI
- 支持本机信任文件夹模式，命令经出站 HTTPS 拉取

## 适用场景

- 诊断 GPU 利用率骤降或 pod 反复重启等集群问题
- 用 Python 或 CI 脚本自动化基础设施调查
- 在终端用自然语言管理多台服务器与多个集群

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L8: The command-line client, Python SDK and in-cluster agent for skyportalai.
> L10: skyportalai's agent, SARA, works on your GPU servers and Kubernetes clusters. It
> L26: 2. skyportalai collects their metrics on a schedule.

## 星数曲线

```mermaid
xychart-beta
    title "SkyportalAi/skyportalai 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-10", "2026-12-29"]
    y-axis "stars" 10 --> 14
    line [11, 13, 13]
```

2026-11-30 11 → 2026-12-29 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a503043862eb` · [字段定义](../../DATASET.md)*
