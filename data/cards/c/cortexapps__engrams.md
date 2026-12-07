# cortexapps/engrams

⭐ 77 · Rust · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/cortexapps/engrams) · [官网](https://engramsfactory.com/) · 组织维护

**企业自托管 agent 沙箱平台：在自己的云中运行编码 agent**

由 Cortex 开源的自托管软件工厂：会话以 OCI 镜像加 agent harness 形式定义，每个 agent 运行在独立的 Firecracker microVM 中，空闲时对 VM 内存与磁盘做快照并在下一提示到来时恢复。生产部署为 Kubernetes 上两个 Helm release，数据经 GCS/S3 与云密钥管理，流量经宿主机过滤代理。附 dashboard、CLI、Slack 集成、24 个内置连接器与触发式 automation。0.x 阶段，接口与线格式会变更，并携带每日 rebase 上游的 Firecracker fork。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每会话独立 Firecracker microVM，KVM 硬件级隔离
- 空闲会话快照为内容寻址块，恢复最快低于 100 ms，存储按哈希去重
- dashboard、CLI、Slack、24 个内置连接器与触发式 automation
- Claude Code 与 Codex 作为内置 harness 提供，也可接入自有 agent

## 适用场景

- 在企业自己的云中运行编码 agent 并保证代码与密钥不出账号
- 通过 Slack 线程、PR 或 webhook 触发持久化记录的 agent 流水线
- 为大量 agent 会话做低成本快照与快速恢复

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: It is an open source alternative to Devin and Factory.ai that runs in your own cloud. It runs Claude Code, Codex, or
> L9: A session is a plain OCI image plus an agent harness. You build the image with `docker build`, enable it once, and e
> L27: - **engrams is not a model provider.** You bring an Anthropic or OpenAI key, or point it at a router such as OpenRo

## 星数曲线

```mermaid
xychart-beta
    title "cortexapps/engrams 星数(近 13 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 58 --> 79
    line [59, 63, 64, 69, 70, 72, 74, 75, 76, 77, 78, 77, 77]
```

2026-11-07 59 → 2026-12-07 77（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `e56472b176d5` · [字段定义](../../DATASET.md)*
