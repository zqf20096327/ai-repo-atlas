# zzz178493/chao-toolbox

⭐ 28 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/zzz178493/chao-toolbox) · [官网](https://github.com/zzz178493/chao-toolbox/releases/latest) · 个人维护 · 中文 README

**向 9 个 AI 客户端一键注入上下文并支持备份还原的 Windows 工具**

本产品是本地运行的 Electron 桌面配置工具，将 Markdown 上下文文件写入 Gemini CLI、Codex、Claude Code、Cursor、DeepSeek Harness 等 9 个 AI 客户端的指定配置路径（如 GEMINI.md、AGENTS.md、CLAUDE.md）。关键机制：独立标记区块写入、首次注入自动备份并记录 SHA-256、卸载时校验哈希后逐字节还原、UTF-8 编码校验；提供内置方案与自定义 .md 导入两种来源。仅提供 Windows x64 便携包，另附 PowerShell 命令行注入器与源码构建脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 个客户端配置路径的一键写入、状态检测与零残留卸载
- 标记区块管理 + .chao-managed 备份 + SHA-256 校验还原
- 自定义 UTF-8 .md 文件校验后替换注入
- GitHub Actions 沙盒回归测试与自动打标签构建便携 ZIP

## 适用场景

- 给多个 AI 编码客户端统一配置同一套中文开发上下文
- 切换注入方案后仍能无损还原客户端原始配置
- 通过命令行脚本在 CI 或批量环境中执行注入/卸载

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L6: 核心提供 **GPT-6.3 Astra**、**Gemini Neon XHigh** 与 **Claude Sonnet 5.6（IrisCode）** 三旗舰全局上下文一键管理工作台，内置安全注入引擎 `install-con
> L46: - 本项目为本地运行的开源桌面配置与 Markdown 上下文管理工具，所有读写、备份与恢复操作均在本机完成，不上传任何用户文件或配置。
> L158: ## 安装入口列表

## 星数曲线

```mermaid
xychart-beta
    title "zzz178493/chao-toolbox 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2027-01-01 28 → 2027-01-02 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5fb5f51dab46` · [字段定义](../../DATASET.md)*
