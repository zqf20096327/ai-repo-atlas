# salmanashraf/mobile-ai-agents

⭐ 41 · JavaScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/salmanashraf/mobile-ai-agents) · [官网](https://salmanashraf.github.io/mobile-ai-agents/) · 个人维护

**移动应用开发的 AI 代理工具集：规划到真机验证**

面向移动端开发的 AI 代理编排工具集（agent harness），通过可复用的 skills 与 workflows 在用户的 AI 编码工具（Claude Code、Codex、Cursor 等）内提供需求澄清、任务拆分、实现、代码与安全审查、真机/模拟器测试及交付报告的全流程。从产品简报、Figma 设计、网站或既有应用出发，保存项目上下文以便跨会话延续。支持 Android、iOS、Flutter、React Native、Kotlin Multiplatform。需 Node.js 18+ 与既有应用项目；setup 不安装 SDK、不构建应用。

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

- 一条 setup 命令安装到 Claude Code/Codex/Cursor/Antigravity 等编码工具
- Plan→Build→Review→Verify→Prepare delivery→Save context 的代理编排流程
- 设备测试：连接模拟器或真机执行检查、截图并输出报告
- 支持 Android/iOS/Flutter/React Native/Kotlin Multiplatform 五种技术栈

## 适用场景

- 在 Claude Code 中用 /mobile-harness 描述需求并由 AI 完成功能实现
- 让代理在 Android 模拟器上验证新功能的运行结果
- 从 Figma 设计出发把界面集成进既有应用
- 对发布候选做代码、安全、UI 与设备检查并生成交付报告

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: An open-source **AI agent harness** for end-to-end mobile app development: planning, implementation, code review, se
> L7: Start with a product brief, Figma design, website, or existing app. **Mobile Harness** provides agent orchestration 
> L100: Connect the services your project needs—such as GitHub, Jira, Figma, and device tools—during setup. Your coding to

## 星数曲线

```mermaid
xychart-beta
    title "salmanashraf/mobile-ai-agents 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-28", "2026-12-03", "2026-12-10", "2026-12-19"]
    y-axis "stars" 35 --> 42
    line [36, 37, 38, 39, 40, 41, 41]
```

2026-11-20 36 → 2026-12-19 41（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `853e4259f6fb` · [字段定义](../../DATASET.md)*
