# piomin/ai-software-factory

⭐ 240 · Dockerfile · 推送 2026-12-05 · [GitHub](https://github.com/piomin/ai-software-factory) · 个人维护

**自托管软件工厂：GitHub issue 自动转为 pull request**

在 Kubernetes/OpenShift 上运行的自托管软件工厂：Tekton Triggers 接收 GitHub 事件（issue、评论、PR review）并触发流水线，由 OpenCode 编码代理与集群内 vLLM 服务的开放模型交互，实现生成实施计划、在新分支实现 issue、开启 PR 并自动合并；每小时扫描 requirements issue 拆解任务。除 GitHub API 调用外全部流量留在集群内。依赖 GPU 节点（每个模型部署请求 2 GPU、180 GiB 内存、Blackwell 世代以支持 NVFP4 量化模型）与三个 Operator（NFD、NVIDIA GPU、OpenShift Pipelines），通过 GitHub App 短期令牌认证，质量门依赖仓库中的 AGENTS.md 规则与人工审批。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四条流水线：新 issue 实现开 PR、@ai 评论作指令、PR review 推送修改、requirements 拆解任务
- vLLM 提供连续批处理与 OpenAI 兼容 API，模型可通过单一配置项更换
- GitHub App 短期安装令牌 + webhook 签名校验 + CEL 过滤
- 技能与子代理以 OCI artifact 版本化，从镜像仓库拉取

## 适用场景

- 在私有集群内用开放模型把 issue 自动实现为 PR
- 通过 @ai 评论以自然语言驱动代码修改与问答
- 按 requirements issue 自动拆解并按依赖顺序派发任务

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: A self-hosted "software factory" that turns GitHub issues and comments into pull requests.
> L5: coding agent (OpenCode) that talks to an open model served by
> L40: |**vLLM**|High-throughput inference with continuous batching, so parallel agents share one GPU deployment. It serve

## 星数曲线

```mermaid
xychart-beta
    title "piomin/ai-software-factory 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 209 --> 242
    line [211, 221, 223, 226, 228, 231, 235, 238, 239, 240]
```

2026-11-26 211 → 2026-12-06 240（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `44410aba34c9` · [字段定义](../../DATASET.md)*
