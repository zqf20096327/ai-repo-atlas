# swastiksingh-dev/Aura-Components-MCP

⭐ 15 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/swastiksingh-dev/Aura-Components-MCP) · [官网](https://aura-mcp-web.vercel.app/) · 个人维护

**面向 AI agent 的 Aura 组件目录 MCP 服务器：检索与核查设计资源**

独立的 Node.js MCP 服务器（over stdio），将 aura.build 公共目录（组件、技能、资产、设计系统）暴露给 MCP 客户端，共 35 个工具。工作流覆盖规划（区分已知事实与建议）、目录检索与 2–4 个候选对比、组件获取与页面脚手架，以及可选的 Chrome 响应式/动效证据检查（需 ffmpeg 编码 WebM）。零运行时依赖，目录查询无需账号；面向使用 MCP 客户端的前端开发者与 AI agent 用户。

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

- 35 个 MCP 工具，零运行时依赖，stdio 通信
- 规划工具将事实、建议与未决问题分开标注，不做混合断言
- 目录默认免费访问，Pro 或权益不明的内容 fail closed，不认证账号
- 可选 Chrome/ffmpeg 提供截图、响应式测量与动效录制证据

## 适用场景

- 在设计简报基础上检索免费组件与设计系统并做候选对比
- 为页面生成带来源与许可说明的实现脚手架
- 用浏览器实测检查页面的响应式与动效表现

## 场景标签

`代码生成` `语义搜索` · 领域:编码与开发

## 证据(README 行号)

> L61: Aura Components MCP is a zero-runtime-dependency Node.js server using MCP over stdio. It exposes Aura's public cata
> L70: The current working tree exposes **35 tools**. The exact names and schemas are generated from source in `docs/v2/to

## 星数曲线

```mermaid
xychart-beta
    title "swastiksingh-dev/Aura-Components-MCP 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-22", "2026-12-28", "2027-01-02"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-03 13 → 2027-01-02 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c01b13b34b45` · [字段定义](../../DATASET.md)*
