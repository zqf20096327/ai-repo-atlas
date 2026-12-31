# Dusk-Theory/duskcode

⭐ 13 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Dusk-Theory/duskcode) · [官网](https://dusk-theory.github.io/duskcode/) · 组织维护

**给开发者的开源 Rust 编码 agent，多客户端多模型接入**

用 Rust 实现的开源编码 agent：一个核心协议（dusk_protocol）驱动桌面、终端与浏览器三种客户端，聊天记录本地 SQLite 保存，无需账号。核心功能包括多模式工作流（MAIN/ORCHESTRATOR/PLAN/TEAM）、按角色的并行 subagents、审批控制、按需加载的 skills 与 MCP 服务器、项目记忆文件，以及 Changes 页面内的 git 暂存/提交/分支/PR 操作。模型通过 API key、OpenAI 兼容服务器或本地运行时接入；插件以签名形式从 Workshop 商店一键安装并运行在沙箱中，密钥存于系统 keychain。安装提供安装脚本、Release 二进制与源码构建三种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一套核心协议驱动桌面/终端/浏览器三客户端
- 模型接入支持 Anthropic、Google、OpenAI 兼容服务器与 Ollama/LM Studio/vLLM 等本地运行时
- 签名插件商店（Workshop），插件在沙箱中运行且不接触密钥
- git 操作与 PR 流程内置于 Changes 页面，不强制 push/amend

## 适用场景

- 在同一套聊天记录下切换桌面、终端或浏览器使用编码 agent
- 通过本地 Ollama/vLLM 离线运行模型完成代码修改
- 用 TEAM 模式让 agent 带领一组子代理按角色分工推进项目
- 从签名商店一键安装插件扩展 provider、工具与界面

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  An open-source coding agent in Rust.
> L24: - **Choice of model.** Anthropic, Google, any OpenAI-compatible server, local
> L93: |Local|Ollama, LM Studio, vLLM and the like on `http://localhost`; nothing leaves the machine.|

## 星数曲线

```mermaid
xychart-beta
    title "Dusk-Theory/duskcode 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-25", "2026-12-31"]
    y-axis "stars" 9 --> 14
    line [10, 12, 13, 13]
```

2026-12-20 10 → 2026-12-31 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f35a360eb0ce` · [字段定义](../../DATASET.md)*
