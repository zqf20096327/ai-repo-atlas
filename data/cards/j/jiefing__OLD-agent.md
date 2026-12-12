# jiefing/OLD-agent

⭐ 3 · Rust · MIT · 推送 2026-12-03 · [GitHub](https://github.com/jiefing/OLD-agent) · 个人维护 · 中文 README

**Win98 复古风格桌面 AI 编程 Agent，中文界面**

以 Node.js/TypeScript（Pi Coding Agent SDK + MCP SDK）为核心、纯原生 Rust（eframe/egui）构建 UI 的 Windows 桌面 AI 编程 Agent。接入 34 个内置提供商预设与自定义 OpenAI 兼容接口，支持项目文件夹读写、命令执行（带确认弹窗）、会话历史与上下文压缩、本地 Skills 与 MCP 服务接入、全局/按提供商代理分流。提供免安装便携包，配置与会话数据存放在程序同级 data/ 目录；源码构建需 Node.js ≥22.19 与 Rust 工具链；当前界面仅支持中文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 34 个提供商预设，支持在线拉取 /models 列表与自定义 OpenAI 兼容接口
- 本地项目文件读写与命令执行（操作确认弹窗）、MCP 服务与本地 Skills 接入
- 绿色便携：配置、凭据与会话均存于程序同级 data/ 目录
- 全局 HTTP/HTTPS/SOCKS5 代理与按提供商代理开关

## 适用场景

- 在 Windows 桌面上通过对话让 Agent 读写和编辑本地项目代码
- 为不同模型提供商分别配置 API Key 与代理分流
- 在无网安装限制的环境中免安装运行（便携版，无需 Node.js 运行时）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: **OLD agent** 是一款极简、纯粹、便携的 **Windows 98 复古风格桌面 AI Agent**。
> L33: - **多提供商与模型支持**：内置 34 个主流提供商预设（DeepSeek、硅基流动 SiliconFlow、OpenAI、Anthropic、Google Gemini、OpenRouter、xAI 等），支持一键在线拉取 
> L35: - **本地项目与工具能力**：支持项目文件夹读写、命令执行（含操作确认弹窗）、历史会话管理、上下文压缩、本地 Skills 与 MCP 服务接入。

## 星数曲线

```mermaid
xychart-beta
    title "jiefing/OLD-agent 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `54cb816aeb79` · [字段定义](../../DATASET.md)*
