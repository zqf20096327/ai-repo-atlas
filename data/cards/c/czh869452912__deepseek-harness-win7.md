# czh869452912/deepseek-harness-win7

⭐ 52 · TypeScript · 推送 2026-12-30 · [GitHub](https://github.com/czh869452912/deepseek-harness-win7) · [官网](https://github.com/czh869452912/deepseek-harness-win7/releases/latest) · 个人维护 · 中文 README

**DeepSeek Harness 的 Win7 兼容 Python 移植版 AI 编程助手**

将 DeepSeek Harness (DSH) 移植到 Windows 7 SP1 及更新系统的非官方 Python 3.8.10 实现：可读取和编辑项目文件、运行 Shell 命令、保存会话。提供 Desktop 安装包（Standard/AIO）、Portable ZIP（自带 Python）和 CLI 三种形态；Web 界面复用固定版本的上游 React 18 前端；组件以 Cordis 插件挂载。模型接入走 DeepSeek API 或 OpenAI 兼容端点。已知问题包括 Win7 工作区 ACL 继承导致的文件读取问题（Issue #4）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Desktop 安装包、Portable ZIP（自带 Python）与 CLI 三种分发形态
- 标准模式提供文件、搜索、Shell、技能、规划与子智能体等工程工具
- 创造模式支持 Python Host 与 JavaScript Client 插件（七个 Cordis 工具）
- 兼容 DeepSeek API 与 OpenAI 兼容端点，可在设置页配置模型提供商

## 适用场景

- 在 Windows 7 SP1 老机器上运行 AI 编程助手
- 在终端用 headless profile 执行项目检查任务
- 通过 Web GUI 管理工作区、会话与权限确认
- 开发 Cordis 插件扩展助手能力

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **DeepSeek Harness Win7（DSH Win7）** 是 DeepSeek Harness 的非官方 Python 3.8.10 移植，面向 Windows 7 SP1 及更新的 Windows。它是可在项目目录中
> L23: 在桌面或 Web 设置中配置模型提供商和 API Key，选择一个工作区即可开始。用户可使用 DeepSeek API，也可按提供商设置配置 OpenAI 兼容端点。通过终端启动时，可以在当前 PowerShell 会话中设置 D
> L45: - **极简模式（Minimal）** 提供编辑器和持久 Shell。**标准模式（Standard）** 提供文件、搜索、Shell、技能、规划和子智能体等工程工具。

## 星数曲线

```mermaid
xychart-beta
    title "czh869452912/deepseek-harness-win7 星数(近 20 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 19 --> 55
    line [22, 24, 25, 26, 27, 28, 29, 30, 32, 33, 37, 39, 40, 41, 44, 45, 46, 51, 52, 52]
```

2026-12-03 22 → 2027-01-02 52（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9b2fe7047c17` · [字段定义](../../DATASET.md)*
