# groundlens-dev/groundlens

⭐ 57 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/groundlens-dev/groundlens) · [官网](https://groundlens.dev) · 组织维护

**确定性校验引擎：核对 AI 回答中的数字、日期与结构化字段并留签名证据**

以 Python 包形式分发的确定性校验引擎（Rust 内核）：将待检回答切分为 claims，用精确检查核对数字、日期与结构化字段与来源记录的一致性，输出 PASS/REVIEW/FAIL 三态判定并写入带哈希链与签名的记录。默认路径不调用 LLM、无需 API key、可本地离线运行；可选接入 LLM-as-a-judge（只升不降）及 Langfuse、OpenTelemetry/Grafana、MCP 服务器等集成。限制：字段语法覆盖部分英文表述，需解释性的内容需路由给评审员或 judge。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性检查优先：FAIL 不进入 judge，judge 只能升级不能放行
- 签名记录带哈希链，支持 JSONL/S3 Object Lock/Azure Blob/Postgres 等存储 sink
- 本地运行无需账号、API key、模型与网络
- 提供 Langfuse、OpenTelemetry/Grafana 与 MCP（Claude Code/Codex/Cursor 等）集成

## 适用场景

- 金融/信贷助手发布前核对回答中的数字与字段是否与来源一致
- 按欧盟 AI 法案高风险策略留存可审计的签名校验记录
- 在 Grafana/Langfuse 中监控回答 FAIL 率并设置告警
- 让 MCP 客户端中的助手在回答前自查草稿

## 场景标签

`模型评测` `金融量化` · 领域:评测与运维

## 证据(README 行号)

> L3: # Deterministic Verification Engine
> L85: Runs locally: no account, no API key, no model, no network. The signed record is in `records/` before `check` retur
> L231: The exact checks catch a figure that is wrong, miscalculated, from another company or of another kind than asked. 

## 星数曲线

```mermaid
xychart-beta
    title "groundlens-dev/groundlens 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-18"]
    y-axis "stars" 33 --> 59
    line [35, 57]
```

2026-12-16 35 → 2026-12-18 57（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `7592b6234717` · [字段定义](../../DATASET.md)*
