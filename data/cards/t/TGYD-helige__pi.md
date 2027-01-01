# TGYD-helige/pi

⭐ 100 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/TGYD-helige/pi) · 组织维护 · 中文 README

**为 Pi AI-agent 运行时提供 MCP 工具的扩展包集合**

面向 Pi 终端与 Pi Roam 的可插拔扩展包 monorepo，每个扩展是独立的 npm 包，通过 MCP 向 LLM 暴露可调用工具。覆盖图片/视频生成、网页与浏览器访问、桌面控制、定时任务、团队协作、飞书/企业微信/钉钉消息集成、持久化记忆（含 Mem0）、权限策略与 OpenTelemetry 遥测。使用需 Node.js 24+ 与 pnpm 10.18.3 构建仓库；提供 ESM 库供宿主应用直接集成，依赖 Pi 0.99+ 获得结构化错误与 codemode 结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20+ 个独立 npm 扩展包，经 MCP 暴露 LLM 可调用工具
- 覆盖飞书/企业微信/钉钉工作台集成与浏览器/桌面自动化
- pi-memory-mem0 基于语义检索跨会话记忆
- pi-telemetry 追踪请求、延迟、token 用量与成本

## 适用场景

- 为 Pi agent 按需添加图像生成、网页搜索或桌面控制工具
- 让 agent 读写飞书文档、钉钉审批与企微共享表格
- 给 agent 配置定时任务与跨会话持久记忆
- 宿主应用以 ESM 库形式复用存储与设置加载能力

## 场景标签

`浏览器自动化` `GUI 自动化` `图像生成` `视频生成` · 领域:效率与自动化

## 证据(README 行号)

> L3: Add tools and workflows to Pi in the terminal or in Pi Roam. Each extension is a separate npm package. Install only 
> L18: pi install npm:@amaster.ai/pi-image-gen
> L73: Use Node.js 24 or later and pnpm 10.18.3 to build the repository. From the repository root, run the following comma

## 星数曲线

```mermaid
xychart-beta
    title "TGYD-helige/pi 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-18", "2026-12-22", "2027-01-01"]
    y-axis "stars" 96 --> 101
    line [97, 98, 99, 100, 100]
```

2026-12-03 97 → 2027-01-01 100（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `29339c42d6c5` · [字段定义](../../DATASET.md)*
