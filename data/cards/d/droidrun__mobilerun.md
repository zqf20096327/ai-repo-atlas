# droidrun/mobilerun

⭐ 10,518 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/droidrun/mobilerun) · [官网](https://mobilerun.ai/framework) · 组织维护

**给 AI agent 一部手机：Android/iOS 自动化框架**

开源移动自动化框架，通过 Python SDK、CLI 或 MCP 服务器控制本地与云端的 Android 和 iOS 设备。支持自然语言目标驱动的 phone-use agent（本地 mobilerun-agents 插件与托管 agent 两种），也可不经 LLM 直接脚本化点击输入，或将录制操作保存为宏回放。云手机提供号码、邮箱、代理与凭据保管，可批量组建设备集群；云资源按额度计费。安装为 pip 包，需 Python 3.11–3.13。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器接入 Claude Code/Codex/Cursor 等客户端控制手机
- 本地与托管两种 agent 任务模式，支持自然语言目标
- 宏回放与录制功能无需 LLM 与 token
- 云手机带号码/邮箱/代理/凭据保管，可扩展为设备集群

## 适用场景

- 让 AI agent 在真机或模拟器上完成应用内操作流程
- 无 API 的应用数据采集与自动化测试
- 批量运行基准测试并获取任务轨迹
- 用 Python 脚本直接控制手机点击与输入

## 场景标签

`GUI 自动化` `Agent 框架` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L31: Mobilerun is an open source framework for controlling real Android phones and iPhones, locally or in the cloud, bui
> L49: ## MCP server for Android and iOS
> L67: Add `--project` to install for one project only. The server runs phones in Mobilerun Cloud; phone and AI usage uses

## 星数曲线

```mermaid
xychart-beta
    title "droidrun/mobilerun 星数(近 17 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 10235 --> 10543
    line [10260, 10269, 10270, 10288, 10323, 10369, 10395, 10410, 10422, 10441, 10455, 10469, 10483, 10491, 10502, 10518, 10518]
```

2026-12-13 10,260 → 2026-12-29 10,518（+258）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `9fc7c92a7001` · [字段定义](../../DATASET.md)*
