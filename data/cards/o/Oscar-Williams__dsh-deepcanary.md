# Oscar-Williams/dsh-deepcanary

⭐ 152 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Oscar-Williams/dsh-deepcanary) · [官网](https://www.npmjs.com/package/dsh-deepcanary) · 个人维护 · 中文 README

**DeepSeek Harness 任务提醒插件：待办收件箱+本地/离席通知**

DeepSeek Harness（DSH）的第三方插件，监视会话、子代理、审批/提问提示与后台任务，无需切换标签页即可发现卡住或需要人工介入的运行。按四个确定性级别（C0–C3）分诊，在原生 DSH 工作区呈现任务收件箱，支持侧边栏指示、快速预览弹窗、免打扰时段与每小时告警上限；用户离开时可按延迟将仅元数据的通知转发到飞书、钉钉、Slack、Telegram 等 10 类 webhook 通道。要求 DSH >=0.3.0-rc.2，通过 dsh plugin 命令或桌面插件面板安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四级告警分诊（Needs Input/Issue/Notice/Silent）与 Pending/Snoozed/History 三个收件箱视图
- 10 类 webhook 离席推送通道，支持 HMAC-SHA256 签名与二次跟进
- 仅元数据隐私策略：不持久化或发送提示词、聊天记录、凭据
- 免打扰时段、每小时告警上限与多标签页去重同步

## 适用场景

- 同时跑多个 agent 会话时不错过阻塞式审批请求
- 长时间后台任务离席时通过手机/IM 接收告警
- 集中处理分散在各会话中的失败与停滞任务

## 场景标签

 · 领域:AI 代理工具/监控与通知

## 证据(README 行号)

> L18: DeepCanary watches your DeepSeek Harness sessions, subagents, approval/question prompts, and background jobs so you
> L36: |**Clear Signal Triage**|Separates authoritative blocking waits (**Needs Input / C3**), repeated failures or stalls

## 星数曲线

```mermaid
xychart-beta
    title "Oscar-Williams/dsh-deepcanary 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-16", "2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 149 --> 186
    line [183, 182, 161, 153, 152, 152]
```

2026-11-27 183 → 2026-12-26 152（-31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7d2049fc9ea4` · [字段定义](../../DATASET.md)*
