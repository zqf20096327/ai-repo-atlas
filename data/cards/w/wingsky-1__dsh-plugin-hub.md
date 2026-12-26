# wingsky-1/dsh-plugin-hub

⭐ 32 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/wingsky-1/dsh-plugin-hub) · 个人维护 · 中文 README

**DeepSeek Harness Web GUI 插件集：通知/用量/MCP 管理/隔离验证**

面向 DSH（DeepSeek Harness）Web GUI 的插件集合，npm 分发，含 1 个聚合包与 4 个功能包：任务事件通知（浏览器 toast + Bark/Webhook）、多 provider 用量统计（适配器框架，内置 DeepSeek 官方与 OpenCode Go）、按工作空间管理 MCP 配置并将 MCP 工具收敛为 4 个原子工具的中间层、以及插件开发的隔离环境浏览器验证。仅适配 DSH 0.3.0-rc.5 基线，不承诺 alpha 兼容；README 声明项目当前处于有限维护阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 4 个功能插件：任务通知、provider 用量统计、MCP 管理、隔离浏览器验证
- MCP 中间层将全部服务器收敛为 4 个原子工具，控制上下文膨胀
- 用量统计支持自定义 mjs 适配器，密钥仅存宿主端
- 仅适配 DSH 0.3.0-rc.5 基线，README 明示有限维护

## 适用场景

- 为 DSH Web GUI 添加任务事件提醒与手机推送
- 统计多 provider 的每日用量与趋势报告
- 按项目/全局两级管理 MCP 服务器配置
- 在隔离环境中验证 DSH 插件开发成果

## 场景标签

 · 领域:AI agent 工具链/插件生态

## 证据(README 行号)

> L19: DSH（DeepSeek Harness）Web GUI 插件集，npm 分发：一键装全家桶，或按需单装。
> L91: |`@wingsky-1/dsh-mcp-manager`|按工作空间管理 MCP 配置与中间层工具接入。|README · 架构图解 · 升级修复|已发布|
> L161: 多 provider 用量统计框架（v2 适配器契约）：常驻胶囊 + 详情面板；内置 DeepSeek 官方（区间记账法推算每日用量 + 峰谷倒计时徽标，官方无用量接口也能算）与 OpenCode Go 开箱即用；自写一个 mj

## 星数曲线

```mermaid
xychart-beta
    title "wingsky-1/dsh-plugin-hub 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-10", "2026-12-26"]
    y-axis "stars" 31 --> 34
    line [32, 33, 32, 32]
```

2026-11-27 32 → 2026-12-26 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e043753fb028` · [字段定义](../../DATASET.md)*
