# Samsung/tizen-agent-skills

⭐ 30 · JavaScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/Samsung/tizen-agent-skills) · [官网](https://github.com/Samsung/tizen-agent-skills#readme) · 组织维护

**让 AI 编码助手安装 SDK 并构建、调试、测试 Tizen 应用的技能插件集**

Samsung 开源的面向 AI 编码助手的 Tizen 开发技能与插件集合，按插件目录组织，每个插件独立版本并可单独安装。首个插件 tizen-sdk-skills 包含 36 个技能、30 个 agent、38 条命令的独立 CLI 及 VS Code 扩展，覆盖 SDK 安装、项目创建与构建（Web/.wgt、Native/.tpk、.NET、RPK、RPM）、模拟器与设备管理、远程调试、证书、dlog 分析与 Playwright 测试；第二个插件面向 Tizen Action Framework 的 provider 开发流程。支持 Claude Code、Cline、Codex CLI、Gemini CLI 等宿主，以自然语言或韩语驱动。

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

- tizen-sdk-skills 提供 36 个技能，覆盖 SDK 安装到调试测试全流程
- 支持 Claude Code、Cline、Codex CLI、Gemini CLI、VS Code 与独立 CLI 多种宿主
- tizen-action-skills 生成 C#/C++/JavaScript/Flutter-Tizen 的 Action Provider 桩代码
- 支持 Tizen 与 Samsung TV 模拟器运行、sdb 设备管理与 dlog 日志分析

## 适用场景

- 让 AI 编码助手代为完成 Tizen 应用的创建、构建与签名
- 通过自然语言命令管理 Tizen/Samsung TV 模拟器与真机调试
- 为设备端 AI Agent 开发并注册 Action Provider
- 用 Playwright 与 gtest 对 Tizen 应用执行自动化测试

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Tizen development skills and plugins for AI coding agents.**
> L7: `tizen-agent-skills` is Samsung's open-source collection of agent skills and plugins that bring
> L27: |`tizen-sdk-skills/`|Automates the Tizen SDK end to end: SDK install, project creation, build, emulator and device 

## 星数曲线

```mermaid
xychart-beta
    title "Samsung/tizen-agent-skills 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-12-04", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-21"]
    y-axis "stars" 20 --> 31
    line [21, 22, 24, 25, 27, 29, 30, 30]
```

2026-11-22 21 → 2026-12-21 30（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `94deb4fb2053` · [字段定义](../../DATASET.md)*
