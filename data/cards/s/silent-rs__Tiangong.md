# silent-rs/Tiangong

⭐ 53 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/silent-rs/Tiangong) · 个人维护 · 中文 README

**面向个人用户的桌面 AI Agent 终端，可操作桌面应用与网页**

基于 Rust、Tauri 和 silent 构建的个人智能终端，主程序负责 ReAct 循环、模型接入、插件运行时、权限与沙箱，并提供 CLI 与 Server 无界面入口。官方插件覆盖文件读写、命令执行、嵌入式浏览器、桌面操控（Computer Use）、长期记忆、Subagent 多智能体协作、定时触发与插件自建。桌面端通过繁星动态 UI 引擎让插件在宿主允许的任意位置插入或叠加界面；支持飞书、微信、QQ Bot 远程控制与手机 H5 远程访问。Computer Use 在 macOS 与 Windows 完整可用，Linux 仅支持控件树读取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Computer Use 插件让 Agent 截图观察并用键鼠/无障碍控件树操作原生桌面应用（macOS/Windows）
- 繁星（Stars）动态 UI 引擎：插件可在宿主允许的任意位置插入、替换或叠加界面
- 多形态插件系统（纯 UI / TypeScript / Node sidecar / WASM）与独立签名发布
- 独立 Sandbox Launcher：macOS Seatbelt / Linux bubblewrap / Windows AppContainer 系统级沙箱

## 适用场景

- 让 Agent 代我操作微信、飞书、系统设置等桌面应用
- 用嵌入式浏览器完成需要登录态的后台操作、表单填写与资料检索
- 通过定时任务与 Webhook 让 Agent 按计划自动执行并推送结果到 IM
- 用 Subagent 做资料搜集、代码实现、测试验证等长期协作任务

## 场景标签

`AI 助手` `GUI 自动化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: 天工是一个基于 Rust、Tauri 和 silent 构建的个人智能终端，以桌面应用为核心形态，同时提供 CLI 与 Server 等无界面运行方式接入脚本、服务或外部消息通道。主程序负责会话与 ReAct 循环、模型接入、插件运
> L11: 官方插件覆盖了日常工作所需的主要能力：读写文件、执行命令和终端、操作嵌入式浏览器、唤起并操控桌面应用、长期记忆、持久 Subagent 协作、定时与触发等。插件同时可以向 Agent 声明工具、向用户贡献界面，让人与 Agent 
> L15: 模型接入由主程序提供：适配 DeepSeek 的上下文缓存机制和 V4 新版接口（`deepseek-v4-pro` / `deepseek-v4-flash`），支持思考模式分档、结构化与文本协议双通道工具调用解析以及流式 KV

## 星数曲线

```mermaid
xychart-beta
    title "silent-rs/Tiangong 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 51 --> 55
    line [52, 53, 52, 53, 54, 53, 53]
```

2026-11-25 52 → 2026-12-24 53（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `6c6fef005818` · [字段定义](../../DATASET.md)*
