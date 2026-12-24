# steveopen1/ALKAID

⭐ 6 · Go · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/steveopen1/ALKAID) · 个人维护 · 中文 README

**给授权渗透测试人员的 AI 自主渗透测试平台**

可自托管的 AI 自主渗透测试平台：给定目标后自主拆解目标、规划意图、调用工具执行、记录事实并确认漏洞，产出含证据链的交付报告。核心是全局资产图加任务探索图的双图状态机，planner–worker 双 agent 事件驱动。本仓库为多方上游的二次开发版本，增加场景可配、意图审核、自定义执行者路由、漏洞编排交付四个可控点，以及深度/广度探索策略的量化仲裁。自声明仅限合法授权与隔离靶场使用，需要 PostgreSQL 16，仅在 linux/amd64 做过启动冒烟验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- planner–worker 双图引擎：目标/意图/事实/漏洞血缘可中断可复盘
- 意图审核链路：LLM 预审后人工批准/驳回/修订，乐观锁落库
- 漏洞交付流水线：复现步骤落库、MITM 报文绑定、三语 docx 报告
- 探索策略四档量化仲裁，缓解单点突破后其他资产漏测

## 适用场景

- 对授权目标执行自主化渗透测试并沉淀证据
- 对发现漏洞自动派生复测或报告子任务
- 在隔离靶场中对比深度优先与广度优先的探索覆盖

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L29: `ALKAID`（原名 `artex-ld`）是一个**可自托管的 AI 自主渗透测试平台**：给一个目标，platform 自己拆目标、规划意图、
> L190: ||planner ×1 + worker ×N 事件驱动；去抖唤醒、门禁、冷热图压缩、预算与截止时间|`server/engine.go`、`agent/planner.go`、`agent/worker.go`|上游 + 二
> L159: 2. **系统 → LLM** 配置模型。支持 Anthropic、OpenAI Chat Completions、OpenAI Responses，

## 星数曲线

```mermaid
xychart-beta
    title "steveopen1/ALKAID 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-18", "2026-12-24"]
    y-axis "stars" 1 --> 26
    line [22, 24, 3, 3]
```

2026-12-10 22 → 2026-12-24 3（-19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `8eb41f631d7a` · [字段定义](../../DATASET.md)*
