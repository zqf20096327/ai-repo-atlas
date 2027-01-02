# fakebri/bri-web-agent

⭐ 3 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/fakebri/bri-web-agent) · 个人维护 · 中文 README

**给 Gemini 网页版加 Goal 自动续跑与多智能体的浏览器扩展**

面向使用 Gemini 网页版（gemini.google.com）的用户，以浏览器扩展（Chrome/Edge/Firefox）形式提供 Goal 多轮自动推进、四套 Workflow 预设、多智能体并行与独立验收、斜杠命令与本地自定义 Skill 导入、MCP 工具白名单与高危命令审批拦截、5 小时/7 天额度与 TPS/上下文实时监控，触达阈值自动暂停并在刷新后恢复。安装走 Releases 发布包或 pnpm 源码构建，依赖 Node.js 20+ 与 pnpm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Goal Workflow 四套预设（极速直跑/标准开发/并行攻坚/无人值守），支持人工介入与 Markdown 报告导出
- 斜杠命令与本地 .md/.txt 自定义 Skill 导入导出，可按标签页独立配置
- 额度与流式速度（TPS）、上下文占用实时监控，触阈值自动暂停
- MCP 工具调用白名单放行与高危命令拦截，支持桌面通知审批

## 适用场景

- 让 Gemini 网页版自动多轮推进长任务并导出执行报告
- 并行拆分子 Agent 处理前端与接口问题
- 监控 Gemini 网页版额度用尽前的任务暂停与恢复
- 为 MCP 工具调用配置审批与白名单风控

## 场景标签

`多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5: 给 Gemini 网页版（`gemini.google.com`）用的浏览器扩展，支持 **Chrome / Edge / Firefox**。
> L7: 把多轮 Goal 自动续跑、斜杠命令、多智能体编排、额度监控、MCP 审批风控和任务模式思考等级解锁整合进一个小巧的浮窗和侧边栏里。
> L29: - **Goal Workflow**：设定目标后自动多轮推进，内置「极速直跑 / 标准开发 / 并行攻坚 / 无人值守」四套预设，支持方案确认、交叉验收、人工介入、任务队列与 Markdown 报告导出。

## 星数曲线

```mermaid
xychart-beta
    title "fakebri/bri-web-agent 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `20951cef2e1b` · [字段定义](../../DATASET.md)*
