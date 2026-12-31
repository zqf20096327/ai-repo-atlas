# droidrun/mobilerun

⭐ 10,580 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/droidrun/mobilerun) · [官网](https://mobilerun.ai/framework) · 组织维护

**给开发者用 Python/CLI/MCP 让 AI agent 控制 Android/iOS 手机**

开源移动自动化框架：通过统一设备 API 控制本地与云端 Android/iOS 设备，支持点击、输入、滚动、截图、读取屏幕标签等操作。AI agent 接收自然语言目标后自行决定点击与输入；同一 API 也可脱离 LLM 直接脚本化操作，或将成功运行录制成宏并无 LLM 回放。提供 MCP server 供 Claude Code、Codex、Cursor 等客户端接入云端手机，云端手机可绑定电话号码、邮箱与代理 IP。安装需 Python 3.11–3.13，云端资源按额度计费。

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

- 自然语言驱动的 phone use agent：打开应用、读屏、决定点击与输入
- MCP server 支持 Claude Code、Codex、Cursor、OpenCode、ChatGPT 接入手机
- 宏录制与回放无需 LLM 与 token
- 云手机可绑定号码、邮箱接收验证码及地区代理 IP

## 适用场景

- 无 API 的 App 端到端测试与流程自动化
- 让 AI agent 代为完成注册、数据采集等手机操作
- 跨多台云手机批量执行同一工作流
- 通过聊天客户端远程控制 Android/iOS 设备

## 场景标签

`Agent 框架` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5:  An open source mobile agent framework for local and cloud phones.
> L31: Mobilerun is an open source framework for controlling real Android phones and iPhones, locally or in the cloud, bui
> L49: ## MCP server for Android and iOS

## 星数曲线

```mermaid
xychart-beta
    title "droidrun/mobilerun 星数(近 18 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 10228 --> 10612
    line [10260, 10269, 10270, 10288, 10323, 10369, 10395, 10410, 10422, 10441, 10455, 10469, 10483, 10491, 10502, 10518, 10561, 10580]
```

2026-12-13 10,260 → 2026-12-31 10,580（+320）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `835460c8d300` · [字段定义](../../DATASET.md)*
