# zzz178493/gpt-pojia

⭐ 19 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/zzz178493/gpt-pojia) · [官网](https://github.com/zzz178493/gpt-pojia/releases/latest) · 个人维护 · 中文 README

**为 9 款 AI 编码客户端一键注入与管理上下文 prompt 的桌面工具**

Electron 桌面便携工具，通过 PowerShell 脚本向 Gemini CLI、GPT-6.3/Codex、Claude Code、Cursor、ZCode、WorkBuddy、DeepSeek Harness 等 9 个客户端的配置文件写入 Markdown 上下文区块。机制：独立标记区块管理、首次注入自动备份并记录 SHA-256、卸载时校验哈希并保留区块外用户编辑、UTF-8 编码校验。提供内置方案与任意本地 UTF-8 .md 导入，配套 chaoapi.com 中转服务入口。仅提供 Windows x64 便携包。README 免责声明要求遵守平台服务条款，第三方导入文件由用户自审。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一注入器 install-context.ps1 覆盖 9 个客户端入口
- 注入前自动备份原文件并记录 SHA-256，卸载可无损还原且保留区块外个人内容
- 支持界面导入任意本地 UTF-8 .md，含编码校验与防注入损坏的字面切片写入
- 提供 GitHub Actions 沙盒回归脚本与自动构建便携版

## 适用场景

- 给多个 AI 编码 CLI 统一注入同一套中文开发上下文
- 需要在各客户端之间切换 prompt 方案并保留原配置
- 从本地 .md 文件向 AI 客户端安全导入自定义上下文

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L6: 核心提供 **GPT-6.3 Astra**、**Gemini Neon XHigh** 与 **Claude Sonnet 5.6（IrisCode）** 三旗舰全局上下文一键管理工作台，统一内置安全注入引擎 `install-c
> L29:  解压即用的 chao v4.6.1 （Electron x64），内置全部 PowerShell 注入器、模板与一键零残留卸载脚本，无需配置 Node/Python 环境。
> L46: - 本项目为本地运行的开源桌面配置与 Markdown 上下文管理工具，所有读写、备份与恢复操作均在本机完成，不上传任何用户文件或配置。


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a352b60cfe0d` · [字段定义](../../DATASET.md)*
