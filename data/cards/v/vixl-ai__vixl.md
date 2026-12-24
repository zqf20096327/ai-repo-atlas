# vixl-ai/vixl

⭐ 22 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/vixl-ai/vixl) · [官网](https://vixl.app/) · 个人维护

**本地优先桌面编码 Agent：自带编辑器、BYOK 与 MCP**

基于 Tauri/Vue.js/TypeScript/Rust 构建的本地优先桌面编码 Agent 应用，采用 BYOK（自带密钥）方式接入 OpenAI 兼容接口或 Ollama 等本地模型宿主。内置默认的 Orchestration/Ask/Plan/Agent 四种 Agent，可通过 /create-agent 自建 Agent 并指定权限与模型；支持 MCP 服务器热断开重连、持久化计划、/create-rule 规则配置、内置编辑器与终端的工作台，以及 Beta 版 SSH 远程项目接入（宿主机无需装服务器或依赖）。提供 release 下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认提供 Orchestration、Ask、Plan、Agent 四种 Agent，可自定义新建
- MCP 渐进式发现：服务器断开重连无需重建系统提示词
- 内置编辑器与终端的完整工作台
- SSH（Beta）远程接入项目，宿主机无需安装依赖

## 适用场景

- 在桌面端用自带密钥接入多家模型进行编码协作
- 连接本地 Ollama 模型做本地化编码 Agent
- 通过 MCP 扩展 Agent 的工具能力
- SSH 远程管理项目而无需在主机装环境

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17:  Local-first BYOK
> L48:  - Build your own agents with `/create-agent` with custom persmissions and models

## 星数曲线

```mermaid
xychart-beta
    title "vixl-ai/vixl 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-25 22 → 2026-12-24 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `d7ad499a165c` · [字段定义](../../DATASET.md)*
