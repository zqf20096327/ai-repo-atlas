# tanbro/uiautomator2-mcp-server

⭐ 62 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/tanbro/uiautomator2-mcp-server) · 个人维护 · 中文 README

**让 AI 通过自然语言控制 Android 设备的 MCP 服务器**

基于 uiautomator2 实现的 MCP 服务器，向 AI 客户端暴露 70 余个工具：截图、点击/滑动、输入文本、应用管理与 UI 元素查询等。支持 STDIO（本地）与 HTTP（远程）两种传输模式，可按标签过滤工具以减少 LLM 混淆，支持 TOML/YAML/JSON 配置文件与环境变量。依赖启用 USB 调试的 Android 设备，主流平台 adb 随 adbutils 轮子附带，无需单独安装。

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

- 70+ 工具覆盖点击、滑动、输入、截图与应用管理
- STDIO/HTTP 双模式与基于标签的工具过滤机制
- TOML/YAML/JSON 配置文件自动发现与环境变量支持
- 可通过 PyInstaller/Nuitka 打包为独立可执行文件

## 适用场景

- 用自然语言驱动 Android UI 自动化测试
- 不写代码快速验证 App 交互原型
- 远程检查设备 UI 层级并截图调试
- 自动执行填表、导航等重复性任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: An MCP server that provides tools for controlling Android devices using uiautomator2.
> L50: - 🔄 **Two Modes** - STDIO for local, HTTP for remote
> L69:     AI[AI Assistant<br/>Claude/GPT/etc.] --> MCP[MCP Protocol]

## 星数曲线

```mermaid
xychart-beta
    title "tanbro/uiautomator2-mcp-server 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-21", "2026-12-22", "2026-12-27"]
    y-axis "stars" 58 --> 64
    line [59, 60, 61, 62, 63, 62, 62]
```

2026-11-28 59 → 2026-12-27 62（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `e401fb28ac86` · [字段定义](../../DATASET.md)*
