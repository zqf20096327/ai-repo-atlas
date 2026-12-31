# Samsung/tizen-agent-skills

⭐ 31 · JavaScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/Samsung/tizen-agent-skills) · [官网](https://github.com/Samsung/tizen-agent-skills#readme) · 组织维护

**为 AI 编码助手提供 Tizen 开发技能与插件的集合**

Samsung 开源的 agent 技能/插件仓库，把 Tizen 平台开发环境接入 AI 编码助手。首个插件 tizen-sdk-skills 含 36 个技能、30 个 agent 与独立 CLI，覆盖 SDK 安装、项目创建、构建（Web/.wgt、Native/.tpk、.NET、RPK、RPM）、模拟器与设备管理（sdb）、签名、远程调试（GDB/netcoredbg/CDP）与 dlog 分析；另一插件 tizen-action-skills 指导 Action Framework provider 的生成、注册与验证。宿主包括 Claude Code、Cline、Codex CLI、Gemini CLI 与 VS Code，各插件带按宿主的安装脚本，要求 Node.js 22+ 与 Git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- tizen-sdk-skills 含 36 个技能、30 个 agent、38 条 tizen-sdk CLI 命令与 VS Code 扩展
- 覆盖 SDK 安装、项目创建/构建、模拟器、设备管理、远程调试与 Playwright 测试
- 支持 Claude Code、Cline、Codex CLI、Gemini CLI 等多种宿主，每宿主附带安装脚本
- tizen-action-skills 生成 C#/C++/JavaScript/Flutter-Tizen 的 Action provider stub

## 适用场景

- 用自然语言让编码助手完成 Tizen 应用的创建、构建与打包
- 在模拟器或真实设备上由 agent 代为安装应用和远程调试
- 分析 dlog 日志与运行 Playwright/gtest 测试
- 开发可供设备端 AI Agent 调用的 Action Framework provider

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: `tizen-agent-skills` is Samsung's open-source collection of agent skills and plugins that bring
> L27: |`tizen-sdk-skills/`|Automates the Tizen SDK end to end: SDK install, project creation, build, emulator and device 

## 星数曲线

```mermaid
xychart-beta
    title "Samsung/tizen-agent-skills 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-28", "2026-12-31"]
    y-axis "stars" 23 --> 32
    line [24, 25, 27, 29, 30, 31, 31]
```

2026-12-01 24 → 2026-12-31 31（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `51c14aa453ac` · [字段定义](../../DATASET.md)*
