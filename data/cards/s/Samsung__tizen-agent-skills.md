# Samsung/tizen-agent-skills

⭐ 30 · JavaScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Samsung/tizen-agent-skills) · [官网](https://github.com/Samsung/tizen-agent-skills#readme) · 组织维护

**给 AI 编码代理用的 Tizen 开发技能与插件集**

三星开源的 agent skills 与插件集合，把 Tizen 平台开发环境接入 AI 编码助手。首个插件 tizen-sdk-skills 含 36 个技能、30 个 agent 和独立 CLI，可让代理安装 Tizen SDK、创建并构建 Web/Native/.NET/RPM 包、运行模拟器、经 sdb 管理设备、签名、远程调试与分析 dlog，支持中英韩自然语言触发。插件按目录独立版本化，每个宿主（Claude Code/Cline/Codex CLI/Gemini CLI/VS Code）配有安装脚本。前置条件为 Node.js 22+ 与 Git。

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

- tizen-sdk-skills 插件含 36 个技能与 38 条 CLI 命令，覆盖 SDK 安装到调试测试全流程
- 支持 Claude Code、Cline、Codex CLI、Gemini CLI、VS Code 等多种宿主，按宿主提供 setup 脚本
- tizen-action-skills 插件自动化 Tizen Action Framework provider 开发流程
- 支持中/英/韩自然语言请求驱动开发任务

## 适用场景

- 让 AI 编码代理自动完成 Tizen 应用的创建、构建与签名
- 通过自然语言安装 Tizen SDK 并管理模拟器与真机设备
- 开发供设备端 AI Agent 调用的 Action Provider
- 用 Playwright 与 gtest 对 Tizen 应用做自动化测试

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Tizen development skills and plugins for AI coding agents.**
> L27: |`tizen-sdk-skills/`|Automates the Tizen SDK end to end: SDK install, project creation, build, emulator and device 

## 星数曲线

```mermaid
xychart-beta
    title "Samsung/tizen-agent-skills 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-12-04", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-23"]
    y-axis "stars" 20 --> 31
    line [21, 22, 24, 25, 27, 29, 30, 30]
```

2026-11-24 21 → 2026-12-23 30（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `755b4701da2e` · [字段定义](../../DATASET.md)*
