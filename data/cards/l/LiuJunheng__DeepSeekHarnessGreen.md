# LiuJunheng/DeepSeekHarnessGreen

⭐ 44 · JavaScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/LiuJunheng/DeepSeekHarnessGreen) · [官网](https://dsh-green.website/) · 个人维护 · 中文 README

**DeepSeek Harness（dsh）的 Windows 绿色便携启动器，双击即用不污染系统**

将 dsh 封装为免命令行使用的本地启动器：内置便携 Node/Python，首次点击「安装环境」自动完成下载与 dsh 安装，全部运行时与会话数据收纳在单目录 runtime/ 下，整包可拷贝迁移、删除即卸载。桌面窗口基于内嵌 WebView2 独立成窗，支持切回浏览器 WebUI。附带 14 款 Apache-2.0 插件（本地 Ollama 接入、跨会话记忆库、规则注入、技能中心、局域网可见性、虚拟桌面 CUA 辅助等），并提供 dsh 核心与绿色版外围两通道独立自更新。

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

- 绿色便携：Node/dsh/会话数据全在 runtime/ 目录，不写注册表、不改 PATH
- 内置 14 款纯插件，含 Ollama 本地模型接入与 SQLite 跨会话记忆库
- dsh 核心（npm/GitHub）与绿色版外围（GitHub/Gitee）双通道独立自更新
- 一键绑定 0.0.0.0 开启局域网访问并自动放行 Windows 防火墙

## 适用场景

- 在 Windows 上免装 Python/Node 一键使用 DeepSeek Harness
- 多台电脑间整目录迁移 AI 助手环境与会话记录
- 通过 Ollama 插件接入本地模型进行离线对话

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: 把 DeepSeek Harness（`dsh`）封装成**双击即用**的本地启动器：不用敲命令、不用单独装 Python / Node、不用手动开浏览器，整包拷走就能用。如同三军帐中一纸调令，点一下即可出征。
> L13: - **🌱 绿色便携**：Node、dsh、npm/pnpm 缓存、会话数据、临时文件**全部在本目录 `runtime/`**——不写用户主目录、不装系统、不写注册表；内置便携 Node/Python，下载国内镜像优先、连不上自

## 星数曲线

```mermaid
xychart-beta
    title "LiuJunheng/DeepSeekHarnessGreen 星数(近 12 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-20"]
    y-axis "stars" 29 --> 45
    line [30, 31, 33, 34, 35, 34, 36, 40, 41, 42, 43, 44]
```

2026-11-21 30 → 2026-12-20 44（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `0511e5be52cf` · [字段定义](../../DATASET.md)*
