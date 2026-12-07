# vastsa/PI-Desktop

⭐ 8,457 · TypeScript · LGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/vastsa/PI-Desktop) · [官网](https://www.aiuo.net) · 组织维护 · 中文 README

**给 AI 编码 agent 的本地优先插件化桌面工作区**

基于 Electron 与 Rust 主机核心的桌面应用，为 AI agent 提供独立持久的工作区，不依赖特定 IDE 或终端。核心提供 Session 管理（钉住/归档/分支/搜索）、Agent/Plan/Goal 三种工作模式、Subagent 与 Worker Session 两级委派编排、权限层与 LAN WebUI 远程接入；工作流通过插件扩展（命令、面板、工具、MCP 服务器等），插件以 .piplug 包或市场分发。模型无关，本地数据默认不离开本机。基于 pi 生态运行时构建，LGPL v3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent/Plan/Goal 三种工作模式与权限层管控
- Subagent 与 Worker Session 的多智能体编排
- 插件系统：命令/面板/浮窗/工具/MCP 服务器等 11 类扩展点
- LAN WebUI：手机浏览器扫码配对继续会话

## 适用场景

- 在独立桌面环境里运行编码 agent 完成日常开发
- 将复杂任务拆给多个并行 worker session 分工完成
- 通过插件把工作区改造成语音 agent、DevOps 控制台等形态
- 在局域网内用手机继续桌面上的 agent 会话

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: ### A modular desktop workspace for AI agents
> L64: ### It is a desktop platform for agent workflows.
> L279: **OpenAI · Anthropic · OpenAI-Compatible APIs · Custom Gateways · Ollama · LM Studio · Local Models**

## 星数曲线

```mermaid
xychart-beta
    title "vastsa/PI-Desktop 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 7096 --> 8580
    line [7219, 7784, 7889, 7919, 7945, 7963, 7979, 7997, 8020, 8049, 8066, 8083, 8111, 8117, 8148, 8168, 8222, 8252, 8282, 8317, 8343, 8370, 8387, 8409, 8431, 8446, 8457]
```

2026-11-07 7,219 → 2026-12-07 8,457（+1,238）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c253baff35de` · [字段定义](../../DATASET.md)*
