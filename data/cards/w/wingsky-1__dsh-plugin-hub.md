# wingsky-1/dsh-plugin-hub

⭐ 34 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/wingsky-1/dsh-plugin-hub) · 个人维护 · 中文 README

**DSH（DeepSeek Harness）Web GUI 插件集：通知/用量/MCP 管理**

面向 DeepSeek Harness（DSH）`0.4.0-rc.1` 的 Web GUI 插件集合，经 npm 分发，含 1 个聚合包与 4 个功能包：任务事件通知中心（浏览器/toast/Bark/Webhook）、多 provider 用量统计框架、按工作空间管理 MCP 配置的服务器管理器、插件开发隔离浏览器验证。通过 `dsh plugin --profile web add` 安装，装/卸/更新后需重启 `dsh web`。仅适配该唯一 rc 版本，不承诺 alpha 或其他版本兼容；当前处于有限维护阶段，多个旧包已退役。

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

- 4 个功能包：任务通知、多 provider 用量统计、MCP 管理器、隔离浏览器验证
- MCP 经中间层收敛为 4 个原子工具，项目级/全局两级配置分工作目录维护
- 用量统计支持自定义 mjs 适配器热插拔，内置 DeepSeek 官方与 OpenCode Go 适配器
- 仅适配 DSH 0.4.0-rc.1 唯一基线，engines 精确钉死

## 适用场景

- 为 DSH web 会话添加任务完成/审批/错误等事件推送提醒
- 统计多 provider 的每日用量、趋势与日/周/月报告
- 按工作空间收敛管理项目级 MCP 服务器配置
- 为 DSH 插件开发提供隔离环境的浏览器验证

## 场景标签

 · 领域:AI 工具生态/插件

## 证据(README 行号)

> L19: DSH（DeepSeek Harness）Web GUI 插件集，npm 分发：一键装全家桶，或按需单装。
> L91: |`@wingsky-1/dsh-mcp-manager`|按工作空间管理 MCP 配置与中间层工具接入。|README · 架构图解 · 升级修复|已发布|
> L161: 多 provider 用量统计框架（v2 适配器契约）：常驻胶囊 + 详情面板；内置 DeepSeek 官方（区间记账法推算每日用量 + 峰谷倒计时徽标，官方无用量接口也能算）与 OpenCode Go 开箱即用；自写一个 mj

## 星数曲线

```mermaid
xychart-beta
    title "wingsky-1/dsh-plugin-hub 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 31 --> 35
    line [33, 32, 33, 34, 34]
```

2026-12-03 33 → 2027-01-02 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `97aa041e2fb0` · [字段定义](../../DATASET.md)*
