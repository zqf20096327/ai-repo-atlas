# zzz178493/chao-toolbox

⭐ 71 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/zzz178493/chao-toolbox) · [官网](https://github.com/zzz178493/chao-toolbox/releases/latest) · 个人维护 · 中文 README

**给 9 大 AI 客户端一键注入上下文与配置的 Windows 桌面工具箱**

Electron x64 便携版桌面工作台，把多个 AI 编码客户端的配置管理收进同一界面：向 Gemini CLI、Codex、Claude Code、Cursor、ZCode、WorkBuddy、DeepSeek Harness 等客户端的配置文件写入带标记区块的 Markdown 上下文，提供 SHA-256 备份、状态徽标回读、零残留卸载。另含 Antigravity 界面汉化、代理写入与 DeepSeek Harness 插件安装功能。通过 GitHub Releases 分发 ZIP，提供 PowerShell 脚本独立注入/卸载途径，CI 自动跑回归脚本。README 声明仅供授权环境研究使用。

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

- 9 大客户端配置文件的一键注入与无损还原，独立标记区块+SHA-256 备份
- PowerShell 注入脚本可脱离桌面端独立运行
- GitHub Actions 回归测试：安装器 34 动作/16 断言、GUI 沙盒 6 轮
- 浅/深双主题磨砂界面，解压即用、内置零残留卸载脚本

## 适用场景

- 给多个 AI 编码客户端统一写入全局上下文/提示词文件
- 导入自定义 .md 提示词到指定客户端并保留原文件备份
- 客户端升级后重新校验与恢复注入状态

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L15: 「chao 工具箱」把 9 大 AI 客户端的上下文与破甲能力收进同一个桌面工作台：**Antigravity 反重力装甲**、**DeepSeek Harness 全量破甲**、**反重力增强**、**热词降敏**、**账号保护
> L236: ## 安装入口列表
> L300: - 本项目为本地运行的开源桌面配置与 Markdown 上下文管理工具，所有读写、备份与恢复操作均在本机完成，不上传任何用户文件或配置。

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `4b2119cac075` · [字段定义](../../DATASET.md)*
