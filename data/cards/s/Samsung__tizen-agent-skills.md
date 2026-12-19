# Samsung/tizen-agent-skills

⭐ 30 · JavaScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/Samsung/tizen-agent-skills) · [官网](https://github.com/Samsung/tizen-agent-skills#readme) · 组织维护

**让 AI 编码代理安装和操作 Tizen SDK 的技能插件集**

三星开源的 agent 技能与插件集合，把 Tizen 平台开发环境接入 Claude Code、Cline、Codex CLI、Gemini CLI 等编码助手。首个插件 tizen-sdk-skills 含 35 个技能与 29 个 agent，覆盖 SDK 安装、项目创建与构建（Web/.wgt、Native/.tpk、.NET、RPK、RPM）、模拟器与 sdb 设备管理、签名证书、远程调试（GDB/netcoredbg/CDP）、dlog 分析与 Playwright 测试；另含 Tizen Action Framework provider 开发插件。需 Node.js 22+ 与 Git，通过 git clone 后按主机运行 setup 脚本安装。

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

- tizen-sdk-skills 提供 35 个技能、29 个 agent 及独立 tizen-sdk CLI（38 条命令）
- 以自然语言（英文/韩文）完成 SDK 安装、构建、模拟器、签名与调试流程
- 支持 Claude Code、Cline、Codex CLI、Gemini CLI、VS Code 及独立 CLI 多种宿主
- 各插件独立版本化，含 VS Code 扩展（Tizen AI Extension）

## 适用场景

- 让编码代理从零安装 Tizen SDK 并创建 Web/Native/.NET 项目
- 用自然语言驱动模拟器、真机 sdb 管理与远程调试
- 为 Samsung TV 应用做构建、签名与 Playwright 测试
- 开发并验证 Tizen Action Framework 的 on-device Agent provider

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
    x-axis ["2026-11-20", "2026-11-25", "2026-11-26", "2026-12-04", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 20 --> 31
    line [21, 22, 24, 25, 27, 29, 30, 30]
```

2026-11-20 21 → 2026-12-19 30（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3cdec5916291` · [字段定义](../../DATASET.md)*
