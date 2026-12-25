# ldfw-cmd/leishen-ctf-agent

⭐ 17 · Go · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/ldfw-cmd/leishen-ctf-agent) · 个人维护 · 中文 README

**本地优先的 CTF 自主解题控制台，多 Agent 闭环解题**

基于开源项目 ARTEX 二次开发的本地优先控制台：Planner 编排多个 Worker 并行侦察/验证/报告，任务、对话、资产、发现、流量与 MCP 工具链集中在一个作战台界面；每次动作经规则、LLM 裁判与人工审批三层防护，请求/响应落盘以支持报告追溯。不内置 API Key，用户在本地自行配置 LLM 连接，Key 仅存本机数据库。需从源码构建（Go/Node/pnpm/PostgreSQL 17），默认仅监听 127.0.0.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Planner/Worker 多 Agent 并行侦察、验证与报告
- 规则→LLM 裁判→人工审批三层防护，拒绝动作也入证据链
- 每次请求/响应落盘，报告可追溯复现
- Key 仅存本机数据库 llm_profiles.api_key，不上传

## 适用场景

- 在已授权的 CTF 比赛中辅助自主解题
- 对自有系统做安全验证并留存证据链
- 团队内自托管一套本地解题工作台

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L3: > 本地优先的 CTF 自主解题控制台。规划、工具调用、证据链与报告闭环，
> L6: 雷神是基于开源项目 ARTEX 的二次开发版：保留其 Planner / Worker / Guard /
> L16: - **多 Agent**：Planner 编排，Worker 并行侦察 / 验证 / 报告

## 星数曲线

```mermaid
xychart-beta
    title "ldfw-cmd/leishen-ctf-agent 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-15", "2026-12-18", "2026-12-22", "2026-12-25"]
    y-axis "stars" 8 --> 18
    line [9, 12, 16, 17, 17]
```

2026-12-10 9 → 2026-12-25 17（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `c7aa48e1700b` · [字段定义](../../DATASET.md)*
