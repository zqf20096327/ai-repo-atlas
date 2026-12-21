# LiuJunheng/DeepSeekHarnessGreen

⭐ 44 · JavaScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/LiuJunheng/DeepSeekHarnessGreen) · [官网](https://dsh-green.website/) · 个人维护 · 中文 README

**DeepSeek Harness（dsh）的 Windows 绿色便携启动器：双击即用**

把 npm 包 DeepSeek Harness（`dsh`）封装为 Windows 本地启动器：下载便携 Node/Python 并本地安装 dsh，提供桌面窗口（内嵌 WebView2）与浏览器 WebUI 两种界面。所有运行时与数据集中在程序目录 `runtime/`，不写注册表与用户主目录，整目录可迁移。附带 14 个纯插件（文件浏览、会话回退/导入、用量统计、Ollama 接入、记忆库、规则注入、技能中心、局域网可见性、虚拟桌面 CUA 等），官方核心与外围启动器双通道独立更新，支持局域网绑定与中英双语界面。需填入 DeepSeek API Key 方可对话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双击启动，自动下载便携 Node/Python 并安装 dsh，绿色便携、整目录迁移
- 内置 14 款纯插件：会话回退/导入、用量统计、Ollama 接入、记忆库、技能中心等
- 官方 dsh 核心与绿色版外围双通道独立更新，更新前自动备份
- 局域网模式绑定 0.0.0.0 并自动放行 Windows 防火墙

## 适用场景

- 在 Windows 上免装 Python/Node 直接使用 dsh
- 多台电脑间整文件夹迁移 dsh 环境与会话数据
- 局域网内用手机/其它电脑访问 WebUI
- 接入本机 Ollama 模型进行对话

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: 把 DeepSeek Harness（`dsh`）封装成**双击即用**的本地启动器：不用敲命令、不用单独装 Python / Node、不用手动开浏览器，整包拷走就能用。如同三军帐中一纸调令，点一下即可出征。
> L14: - **📦 内置 14 款实用插件**：会话回退 / 导入、用量统计、文件浏览、清理归档、侧边栏、背景影画、**Ollama 本地大模型接入**、**祖宗记忆库（跨会话自动记忆，v3 默认关闭）**、**用户规则注入（类似 TRA

## 星数曲线

```mermaid
xychart-beta
    title "LiuJunheng/DeepSeekHarnessGreen 星数(近 12 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-20", "2026-12-21"]
    y-axis "stars" 30 --> 45
    line [31, 33, 34, 35, 34, 36, 40, 41, 42, 43, 44, 44]
```

2026-11-22 31 → 2026-12-21 44（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `b83f37578f00` · [字段定义](../../DATASET.md)*
