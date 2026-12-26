# vastsa/PI-Desktop

⭐ 8,741 · TypeScript · LGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/vastsa/PI-Desktop) · [官网](https://www.aiuo.net) · 组织维护 · 中文 README

**给 AI 编码 agent 的本地优先可扩展桌面工作区**

Electron + Rust 内核构建的跨平台桌面应用，将项目、agent 会话、模型配置、插件整合进一个持久工作区。内置 Agent/PTC/Plan/Goal 四种执行模式，支持 Subagents 与 Worker Session 两级多 agent 委派，插件可添加面板、组件、工具、MCP 服务器与后台服务，经 .piplug 包或市场分发。数据默认存本地、API 凭证存系统钥匙串，无强制账号；模型经用户自配的 Provider 直连。提供 LAN WebUI 与 HTTPS 反向代理两种远程访问方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent/PTC/Plan/Goal 四种内置执行模式，特权操作经权限层审批
- Subagents 与可检视的 Worker Session 多 agent 编排
- 插件系统：面板/浮窗/工具/技能/MCP 服务器/.piplug 分发
- 模型可替换：OpenAI/Anthropic/Ollama/LM Studio/自定义网关

## 适用场景

- 在独立于 IDE 和终端的桌面环境里运行编码 agent
- 把复杂任务拆分给多个并行 agent 会话协作完成
- 本地/云端模型按任务切换，私有任务走本地模型
- 通过手机浏览器在同一网络下继续桌面上的 agent 会话

## 场景标签

`编码 Agent` `多智能体` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L153: Read code, edit files, run commands, test, and iterate.
> L5: ### A modular desktop workspace for AI agents
> L312: **OpenAI · Anthropic · OpenAI-Compatible APIs · Custom Gateways · Ollama · LM Studio · Local Models**

## 星数曲线

```mermaid
xychart-beta
    title "vastsa/PI-Desktop 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 8204 --> 8789
    line [8252, 8282, 8317, 8343, 8370, 8387, 8409, 8431, 8446, 8457, 8473, 8513, 8534, 8550, 8559, 8565, 8583, 8593, 8618, 8632, 8646, 8658, 8673, 8692, 8720, 8730, 8741]
```

2026-11-27 8,252 → 2026-12-26 8,741（+489）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4c978d0e17ca` · [字段定义](../../DATASET.md)*
