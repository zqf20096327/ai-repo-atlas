# crftwr/keyhac

⭐ 18 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/crftwr/keyhac) · [官网](https://crftwr.github.io/keyhac/) · 个人维护

**给 Windows/macOS 用户提供 Python 脚本化的键盘定制与自动化**

通过系统级键盘钩子，让用户用一个 config.py 完成按键重映射、按键绑定 Python 函数、驱动窗口/应用/剪贴板等操作，同一配置在两个平台通用。可选接入 MCP 客户端（如 Claude Desktop），由 AI 读取辅助功能树、编写并调试自动化 Action；生成的动作离线以普通 Python 运行，不依赖模型。AI 集成默认关闭，端点仅监听 loopback、带 token 且一小时后自动关闭。提供安装包、Homebrew、winget 与源码运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 系统级键盘钩子，config.py 一份配置跨 Windows/macOS 运行
- 按应用/窗口标题/AX 与 UI Automation 焦点路径匹配按键表
- MCP 端点让 AI 客户端读取辅助功能树并生成、调试 Action，运行期无需 AI
- 剪贴板持久历史、键盘宏、窗口控制与用户自定义修饰键

## 适用场景

- 把常用操作绑定到按键，驱动没有 API 的桌面应用
- 录制回放键盘宏、管理剪贴板历史
- 让 AI 代写自动化脚本，之后离线按键触发

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Python-scriptable keyboard customization for **Windows and macOS**.
> L53: - **AI-authored actions**: let an AI assistant read the screen and write the automation
> L75: From then on it runs in milliseconds, offline, with no tokens and no model — the AI was

## 星数曲线

```mermaid
xychart-beta
    title "crftwr/keyhac 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-23", "2026-12-28"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-11-29 16 → 2026-12-28 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `5f9210abd1d7` · [字段定义](../../DATASET.md)*
