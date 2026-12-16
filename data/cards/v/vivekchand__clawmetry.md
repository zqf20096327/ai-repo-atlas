# vivekchand/clawmetry

⭐ 443 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/vivekchand/clawmetry) · [官网](https://clawmetry.com) · 个人维护 · 中文 README

**为 AI agent 运行时提供会话、工具调用、token 与成本监控的观测平台**

ClawMetry 读取本机各 agent 运行时已写入的会话文件与日志，无需 SDK 或代码改动，在单一仪表盘展示会话时间线、逐工具回放、token 与成本分解、上下文窗口利用率及异常信号（循环、重复失败）。支持 32 个运行时，其中 4 个由开源免费版读取，其余由闭源 clawmetry-pro 读取；另提供审批拦截、告警路由与物理 AI 试点观测。默认仅观测，控制功能需显式开启，数据默认不出本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 读取本地会话文件与日志，无需 SDK、代码改动或插桩
- 按 provider 独立测量上下文窗口利用率，并标注数据来源（model_table/observed_floor/default 等）
- 告警支持预算上限、错误激增、agent 离线，路由到 Slack/Discord/PagerDuty/Telegram/Email
- 默认数据不出本机，连接上传采用端到端加密，出口目标在 docs/EGRESS.md 逐项清点

## 适用场景

- 在一台机器上统一查看多个 agent 运行时的会话与成本
- 按模型/会话/天追踪 token 花费并设置预算上限告警
- 在工具调用执行前暂停并审批高风险操作
- 人形机器人、机器狗、无人机试点的意图与遥测对齐观测

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L15: **Observability and governance for digital agents and physical AI.** Follow
> L54: |**What it does**|Reads the session files and logs your agents already write. No SDK, no code change, no instrument
> L56: |**What's free**|`pip install clawmetry` reads **OpenClaw, NVIDIA NemoClaw, Goose and Qwen Code** with no account, 

## 星数曲线

```mermaid
xychart-beta
    title "vivekchand/clawmetry 星数(近 7 点)"
    x-axis ["2026-11-17", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-07", "2026-12-10", "2026-12-16"]
    y-axis "stars" 436 --> 444
    line [439, 437, 439, 440, 441, 443, 443]
```

2026-11-17 439 → 2026-12-16 443（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `7c13e8878c3d` · [字段定义](../../DATASET.md)*
