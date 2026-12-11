# wingsky-1/dsh-plugin-hub

⭐ 32 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/wingsky-1/dsh-plugin-hub) · 个人维护 · 中文 README

**DSH (DeepSeek Harness) Web GUI 的插件集：通知/用量/MCP管理**

面向 DeepSeek Harness（DSH）CLI 的 Web GUI 插件集合，经 npm 分发，含 1 个聚合包与 4 个功能包：任务事件通知（浏览器/系统 toast/Bark/Webhook）、多 provider 用量统计（内置 DeepSeek 官方与 OpenCode Go 适配器）、按工作空间管理 MCP 服务器的管理器、以及插件开发的隔离环境浏览器验证。仅适配 DSH `0.2.2-rc.5`（Cordis 4.1.0），需 Node >=24.9，安装/卸载/更新后需重启 dsh web；当前处于有限维护阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 类任务事件双通道通知，经 Bark/Webhook 推送到手机
- 多 provider 用量统计框架，支持自定义 mjs 适配器热插拔
- MCP 经中间层收敛为 4 个原子工具，项目级/全局两级配置按工作目录隔离
- 隔离环境浏览器验证：临时 DSH_HOME/profile/端口/浏览器四重隔离

## 适用场景

- 任务执行完成或出错时在手机接收提醒
- 统计每日/每周/每月的模型用量与成本趋势
- 为多个项目分别维护各自的 MCP 服务器配置
- 开发 DSH 插件时在隔离环境中做浏览器验证

## 场景标签

 · 领域:开发工具/AI agent 工具链插件

## 证据(README 行号)

> L19: DSH（DeepSeek Harness）Web GUI 插件集，npm 分发：一键装全家桶，或按需单装。
> L88: |`@wingsky-1/dsh-notifier`|浏览器、宿主 toast、Bark 与 Webhook 任务事件通知。|README · 架构图解|已发布|
> L90: |`@wingsky-1/dsh-mcp-manager`|按工作空间管理 MCP 配置与中间层工具接入。|README · 架构图解 · 升级修复|已发布|
> L160: 多 provider 用量统计框架（v2 适配器契约）：常驻胶囊 + 详情面板；内置 DeepSeek 官方（区间记账法推算每日用量 + 峰谷倒计时徽标，官方无用量接口也能算）与 OpenCode Go 开箱即用；自写一个 mj

## 星数曲线

```mermaid
xychart-beta
    title "wingsky-1/dsh-plugin-hub 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-11-28", "2026-12-10", "2026-12-11"]
    y-axis "stars" 31 --> 34
    line [32, 33, 32, 32]
```

2026-11-12 32 → 2026-12-11 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `f6c39c9a77ff` · [字段定义](../../DATASET.md)*
