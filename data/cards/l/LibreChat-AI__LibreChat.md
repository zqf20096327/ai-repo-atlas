# LibreChat-AI/LibreChat

⭐ 48,627 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/LibreChat-AI/LibreChat) · [官网](https://librechat.ai/) · 组织维护 · 中文 README

**自托管 AI 聊天平台：统一接入多家模型与本地模型**

LibreChat 是自托管的开源 AI 聊天平台，在单一界面统一接入多家 AI 服务商及本地模型。功能覆盖多用户认证（OAuth2/LDAP/邮箱）、Agent 构建（无代码构建器、市场、子代理、SKILL.md 技能）、MCP 工具、Code Interpreter 沙箱执行、网络搜索、图像与语音生成、对话导入导出、管理面板等。部署支持 Docker、Railway、Sealos 等，配置经 librechat.yaml 管理，UI 支持 30+ 种语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 35,411 位贡献者
- 涨星:近 1 天 **+80**(自 20261016 起算)
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 统一接入多家服务商与 OpenAI 兼容自定义端点及本地运行时（Ollama、koboldcpp 等）
- Agent 体系：无代码构建器、市场、子代理、Skills、MCP 工具
- Code Interpreter 沙箱执行支持 Python/Node.js/Go 等 9 种语言
- 多用户安全认证（OAuth2、LDAP、Email）与管理面板

## 适用场景

- 自托管统一管理个人或团队的多模型对话
- 为企业内部搭建带权限与审计的多用户 AI 网关
- 用无代码方式构建并共享专用 Agent
- 配合本地模型实现私有化 AI 部署

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L170: LibreChat is a self-hosted AI chat platform that unifies all major AI providers in a single, privacy-focused inter
> L172: Beyond chat, LibreChat provides AI Agents, Model Context Protocol (MCP) support, Artifacts, Code Interpreter, cust

## 星数曲线

```mermaid
xychart-beta
    title "LibreChat-AI/LibreChat 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 47460 --> 48701
    line [47563, 47588, 47624, 47647, 47709, 47758, 47798, 47840, 47865, 47897, 47947, 48044, 48092, 48123, 48147, 48185, 48244, 48267, 48324, 48352, 48390, 48407, 48439, 48479, 48534, 48570, 48598]
```

2026-11-27 47,563 → 2026-12-26 48,598（+1,035）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ca2dab33c63b` · [字段定义](../../DATASET.md)*
