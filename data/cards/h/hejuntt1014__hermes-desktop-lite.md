# hejuntt1014/hermes-desktop-lite

⭐ 3 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/hejuntt1014/hermes-desktop-lite) · 个人维护 · 中文 README

**Hermes Agent 的第三方轻量桌面/移动客户端**

连接自建 Hermes 网关的社区第三方客户端，桌面端用 Rust + GPUI，移动端用 Flutter。提供 13 套内置主题（9 套实时动画）与 AI 生成主题功能，桌面宠物「小可酱」由网关上的独立 Hermes 会话驱动，支持 Windows 工作屏、LiteCUA 电脑控制、桌面 MCP 工具接入。性能上给出与官方 Hermes Desktop 的对比测量数据（冷启动 0.85 秒、专用内存约为官方的七分之一）。安装包未经代码签名，提供 sha256 校验；macOS 版尚未真机验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面端 Rust + GPUI、移动端 Flutter，覆盖 Windows/macOS/Linux/Android/iOS
- 桌面宠物由网关侧独立 Hermes 会话驱动，支持养成、动作习惯与自我进化
- AI 主题设计：根据描述生成配色、粒子效果与背景图
- Windows 工作屏与 LiteCUA 引擎实现远程电脑控制

## 适用场景

- 连接自建 Hermes 网关，在桌面或移动端进行 AI 对话
- 想要启动快、占用低且界面可深度定制的客户端
- 让 AI 桌面宠物感知电脑状态并陪伴互动
- 让 Hermes 在副屏或后台操作电脑应用

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: Hermes Lite 是连接自建 Hermes 网关的第三方客户端，提供桌面端（Rust + GPUI）和移动端（Flutter）。
> L19: > Hermes Lite 是社区项目，并非 Nous Research 官方出品。
> L26: - **桌面 MCP** 在「设置 → MCP → 这台电脑」添加本机工具。开启电脑使用后，Lite 会为支持的网关档案自动配置桥接插件，包括新建的档案。

## 星数曲线

```mermaid
xychart-beta
    title "hejuntt1014/hermes-desktop-lite 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `60c26cedf76d` · [字段定义](../../DATASET.md)*
