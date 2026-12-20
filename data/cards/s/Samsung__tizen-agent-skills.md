# Samsung/tizen-agent-skills

⭐ 30 · JavaScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/Samsung/tizen-agent-skills) · [官网](https://github.com/Samsung/tizen-agent-skills#readme) · 组织维护

**为 AI 编码助手提供 Tizen 平台开发技能与插件**

Samsung 开源的 agent 技能与插件集合，把 Tizen 开发环境接入 Claude Code、Cline、Codex CLI、Gemini CLI 等 AI 编码助手。每个顶层目录是独立版本化的插件；首个插件 tizen-sdk-skills 包含 36 个技能，让 agent 通过自然语言（英文/韩文）完成 Tizen SDK 安装、Web/Native/.NET/RPK/RPM 项目创建构建、模拟器与设备管理、远程调试（GDB/netcoredbg/CDP）、证书管理、dlog 分析与 Playwright 测试。前置要求 Node.js 22+ 与 Git，通过 git clone 后按主机运行 setup 脚本安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- tizen-sdk-skills 含 36 技能、30 agents 及独立 tizen-sdk CLI（38 命令）
- 支持 Claude Code、Cline、Codex CLI、Gemini CLI、VS Code 等宿主，各主机有独立 setup 脚本
- 覆盖 SDK 安装到调试、签名、测试的端到端 Tizen 开发流程
- tizen-action-skills 支持 C#/C++/JavaScript/Flutter-Tizen 的 Action Provider 生成与注册

## 适用场景

- 让 AI 编码助手用自然语言完成 Tizen 应用的创建、构建与调试
- 在 Samsung TV 模拟器上开发并测试 TV 应用
- 为 Tizen 设备上的 on-device AI Agent 开发 Action Provider

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7: `tizen-agent-skills` is Samsung's open-source collection of agent skills and plugins that bring
> L27: |`tizen-sdk-skills/`|Automates the Tizen SDK end to end: SDK install, project creation, build, emulator and device 

## 星数曲线

```mermaid
xychart-beta
    title "Samsung/tizen-agent-skills 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-11-26", "2026-12-04", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-20"]
    y-axis "stars" 20 --> 31
    line [21, 22, 24, 25, 27, 29, 30, 30]
```

2026-11-21 21 → 2026-12-20 30（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `553dceacd891` · [字段定义](../../DATASET.md)*
