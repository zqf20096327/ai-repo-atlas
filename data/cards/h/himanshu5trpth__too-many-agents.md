# himanshu5trpth/too-many-agents

⭐ 8 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/himanshu5trpth/too-many-agents) · 个人维护

**给多 AI agent 团队提供终端统一编排与共享世界模型的控制平面**

终端运行的 vendor-neutral 控制平面（命令 tma），把云模型 API、本地 Ollama、CLI harness（Claude Code/Codex 等）、托管持久 agent、确定性 Python 验证器与人工审批接入同一项目团队。核心机制包括 SQLite WAL 追加式事件存储、JSON-LD 快照导出、Subjective Logic 冲突检测与 ATMS 信念修订、HMAC 能力衰减令牌、信息流控制标签与 MCP 工具 schema 哈希固定。Python 3.11+ 零强制第三方包、零必需 API key；五类 agent 分类中部分适配器状态为契约已定义或待跟进。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 五类 agent 分类（API/本地运行时/CLI harness/托管持久 agent/确定性与人工）并声明各自能力边界
- Subjective Logic 冲突检测（κ>0.25 标记 CONTESTED）与 ATMS 向下游传播 STALE
- AttenuatedToken（Macaroons 链）限制子 agent 只缩不扩的委托范围
- 本地 agent 在 Win32 Job Object/POSIX 进程组沙箱内执行，预执行 Monte Carlo 比较候选 agent

## 适用场景

- 科研团队把受限本地数据限定在零外联的本地 agent 内处理
- 在花费 API 预算前用仿真比较不同 agent 分配方案
- 对发布/推送/社媒发布等不可逆操作设置人工审批门

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: Too Many Agents (`/tma`, terminal command `tma`) is a vendor-neutral terminal control plane for orchestrating heter
> L16: Teams rarely lose control of AI workflows because models write weak prose. Work breaks when five separate tools hol

## 星数曲线

```mermaid
xychart-beta
    title "himanshu5trpth/too-many-agents 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-15", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 9
    line [4, 5, 7, 8, 8]
```

2026-12-12 4 → 2026-12-26 8（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `af5f4b0bdc3f` · [字段定义](../../DATASET.md)*
