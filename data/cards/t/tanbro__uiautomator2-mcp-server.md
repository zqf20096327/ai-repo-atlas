# tanbro/uiautomator2-mcp-server

⭐ 62 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/tanbro/uiautomator2-mcp-server) · 个人维护 · 中文 README

**让 AI 通过 MCP 控制 Android 设备的服务器**

基于 uiautomator2 的 MCP 服务器，向 MCP 客户端暴露 70+ 工具，覆盖点击/滑动/输入、应用管理、截图与 UI 层级读取、XPath 元素交互等 Android 设备操作。用户在 Claude Desktop 等 MCP 客户端中配置后，用自然语言驱动设备自动化。支持 STDIO 本地与 HTTP 远程两种运行模式、基于标签的工具过滤以减少暴露给 LLM 的工具数量、TOML/YAML/JSON 配置文件自动发现，可用 PyInstaller 打包为免 Python 运行时的独立可执行文件，并内置 AI 驱动的 UI 测试框架。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 70+ 工具：点击、滑动、输入、应用管理、截图、XPath 元素交互
- STDIO 本地与 HTTP 远程两种运行模式，HTTP 支持鉴权
- 基于标签的工具过滤，控制暴露给 LLM 的工具集
- 可用 PyInstaller/Nuitka 打包为独立可执行文件，或经 uvx 免安装运行

## 适用场景

- 用自然语言执行 Android UI 自动化测试
- 不写代码快速验证 App 交互原型
- 自动化重复性任务如表单填写、页面导航
- 远程读取 UI 层级与截图做调试

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: An MCP server that provides tools for controlling Android devices using uiautomator2.
> L20: > Use AI to automate your Android device: take screenshots, tap/swipe, manage apps, send text, and more.
> L50: - 🔄 **Two Modes** - STDIO for local, HTTP for remote

## 星数曲线

```mermaid
xychart-beta
    title "tanbro/uiautomator2-mcp-server 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-13", "2026-11-15", "2026-11-19", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 52 --> 63
    line [53, 55, 56, 57, 58, 59, 60, 61, 62, 62]
```

2026-11-07 53 → 2026-12-07 62（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `dd58b3e9afb1` · [字段定义](../../DATASET.md)*
