# droidrun/mobilerun

⭐ 10,619 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/droidrun/mobilerun) · [官网](https://mobilerun.ai/framework) · 组织维护 · 中文 README

**让 AI agent 用自然语言控制 Android/iOS 手机完成任务的框架**

开源移动自动化框架，支持通过 Python、CLI 或 MCP 服务器控制本地设备、模拟器和云端手机集群。核心机制：一套类型化设备 API（tap_text 等按可见标签定位元素）、录制回放宏（无需 LLM）、凭据保管与屏幕脱敏、验证码手机号/邮箱。本地 agent 附加组件不需云账号；托管任务与云手机消耗付费额度。需 Python 3.11–3.13，云手机创建依赖住宅代理。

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

- 通过 MCP 服务器将手机接入 Claude Code、Codex、Cursor、ChatGPT 等 AI 客户端
- 设备 API 可脱离 LLM 直接脚本控制，或录制宏无 LLM 回放
- 云端手机支持独立手机号、邮箱、凭据与住宅代理配置
- 凭据打字带前台应用校验，失败时拒绝输入

## 适用场景

- 让 AI agent 用一句话完成 App 内测试、注册流程和数据采集
- 对无 API 的应用自动化收集数据
- 在云手机集群上批量跑移动测试与基准
- 通过聊天客户端远程操控 Android/iOS 手机

## 场景标签

`Agent 框架` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Computer use for Android and iOS: give an AI agent a phone.
> L40: Mobilerun is an open source framework for controlling real Android phones and iPhones, locally or in the cloud, bui
> L60: Give Claude access to a phone through the hosted MCP server. This command configures Claude Code and prints the sig

## 星数曲线

```mermaid
xychart-beta
    title "droidrun/mobilerun 星数(近 20 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10226 --> 10642
    line [10260, 10269, 10270, 10288, 10323, 10369, 10395, 10410, 10422, 10441, 10455, 10469, 10483, 10491, 10502, 10518, 10561, 10580, 10608, 10608]
```

2026-12-13 10,260 → 2027-01-02 10,608（+348）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `3597f444fd2c` · [字段定义](../../DATASET.md)*
