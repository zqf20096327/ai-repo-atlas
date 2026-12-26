# LiuJunheng/DeepSeekHarnessGreen

⭐ 44 · JavaScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/LiuJunheng/DeepSeekHarnessGreen) · [官网](https://dsh-green.website/) · 个人维护 · 中文 README

**给 DeepSeek Harness(dsh) 的一键绿色启动器，免装环境即开即用**

把 DeepSeek Harness（dsh）CLI 封装为 Windows 便携启动器：首次点击「安装环境」自动下载便携 Node/Python 并安装 dsh，之后双击启动服务，默认以内嵌 WebView2 独立桌面窗口打开 WebUI。所有运行时、npm 缓存与会话数据集中在程序目录 runtime/ 内，不写注册表与用户主目录，整目录可拷贝迁移。内置 14 个 Apache-2.0 纯插件（文件浏览、用量统计、Ollama 接入、跨会话记忆库、规则注入、技能中心等），支持官方核心与外围包双通道独立自更新，可绑定 0.0.0.0 提供局域网访问。使用需填入 DeepSeek API Key。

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

- 双击启动：自动下载便携 Node/Python 并安装 dsh，不写注册表不污染系统
- 内嵌 WebView2 桌面窗口与浏览器 WebUI 双模式可切换
- 内置 14 款插件：Ollama 本地模型接入、SQLite 跨会话记忆库、技能中心、用量统计等
- 官方核心（npm）与绿色版外围双通道独立自更新，更新前自动备份

## 适用场景

- 在 Windows 上免配置命令行环境直接使用 DeepSeek Harness
- 把 AI 工作环境放在一个文件夹里随身迁移、卸载即删无残留
- 手机或局域网内其他电脑远程访问本机 dsh WebUI
- 给 dsh 补充会话回退、永久删除、记忆沉淀等官方缺失功能

## 场景标签

 · 领域:AI 工具/开发运行环境

## 证据(README 行号)

> L5: 把 DeepSeek Harness（`dsh`）封装成**双击即用**的本地启动器：不用敲命令、不用单独装 Python / Node、不用手动开浏览器，整包拷走就能用。如同三军帐中一纸调令，点一下即可出征。
> L13: - **🌱 绿色便携**：Node、dsh、npm/pnpm 缓存、会话数据、临时文件**全部在本目录 `runtime/`**——不写用户主目录、不装系统、不写注册表；内置便携 Node/Python，下载国内镜像优先、连不上自
> L24: 4. 网页里：设置 → 模型 → 填入 **DeepSeek API Key**，并**选择工作区**（让 AI 干活的文件夹）；

## 星数曲线

```mermaid
xychart-beta
    title "LiuJunheng/DeepSeekHarnessGreen 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-20", "2026-12-26"]
    y-axis "stars" 33 --> 45
    line [34, 35, 34, 36, 40, 41, 42, 43, 44, 44]
```

2026-11-27 34 → 2026-12-26 44（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `0dc1636e6911` · [字段定义](../../DATASET.md)*
