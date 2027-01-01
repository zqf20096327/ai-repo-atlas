# Smana/runlore

⭐ 24 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Smana/runlore) · 个人维护

**调查事故并沉淀知识库的开源 SRE agent**

开源 SRE agent：接收告警或事件触发后读取集群、指标、日志和网络流，生成带置信度的根因结论并发送到 Slack/Matrix。默认只读，唯一写操作是通过人工评审的 Git PR。每次调查的知识以 markdown 条目合入用户自有的知识库仓库，重复事故走两步模型调用的即时召回而非重新调查，召回需通过结构匹配、领先幅度与对抗验证三道门槛。单 Go 二进制，Helm 部署到用户集群。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 事故调查输出带置信度的根因结论与证据链，发送到 Slack/Matrix
- 调查结果经人工合并 PR 后形成自有知识库，重复事故即时召回
- 召回设三重门槛：结构匹配、领先幅度、按实际解决记录加权，并有对抗验证
- 支持 MCP client/server，可接入任意 MCP 服务器扩展工具

## 适用场景

- Kubernetes 集群告警触发后自动做根因调查并推送结论到聊天
- 把事故处理经验沉淀为团队自有、可检索的知识库
- 通过知识库复用让重复事故秒级获得答案并降低模型调用成本

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L5: **An open-source SRE agent that investigates incidents — and remembers what it learns.**
> L18: RunLore is an open-source SRE agent that investigates any incident — *what changed? what's wrong?*
> L19: — and posts a confidence-scored root cause to chat (Slack, Matrix…). It is **read-only by default**:

## 星数曲线

```mermaid
xychart-beta
    title "Smana/runlore 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-22", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 19 --> 25
    line [20, 21, 22, 23, 24, 24]
```

2026-12-02 20 → 2027-01-01 24（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `e1c3a8d3a132` · [字段定义](../../DATASET.md)*
