# tiefeiyu/qt-commander

⭐ 13 · C++ · MIT · 推送 2026-12-08 · [GitHub](https://github.com/tiefeiyu/qt-commander) · 个人维护

**给 AI agent 提供实时 Qt GUI 自动化的 MCP server**

将一个小型进程内运行时注入正在运行的 Qt 应用（QWidget 或 QML/QQuickWindow），通过本地 JSON-RPC 暴露其实时对象树，并以 MCP server 形式供 AI agent 调用：支持查询实时 UI 树、act/get/set/call 操作、截图与标注、QML 源码定位。注册 21 个 MCP 工具，支持链接模式与注入（Windows/Linux）两种接入方式， Qt 5.15.2 与 Qt 6.8.3 已验证，提供预构建 artifact 下载（无需 C++ 编译器）或本地构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 注入运行中的 Qt 进程并查询实时对象树，无快照文件与过期索引
- 21 个 MCP 工具：query/act/get/set/call/screenshot/batch/source 等
- 支持原生注入、启动时预加载与链接模式三种接入方式
- 覆盖 QWidget 与 QML-only 应用，Windows/Linux 双平台

## 适用场景

- 让 Claude Code/Cursor 等 MCP 客户端驱动并测试 Qt 桌面应用界面
- 对运行中的 Qt 程序做实时 UI 检查与自动化操作
- 为 GUI 自动化测试截图、标注并定位 QML 源码

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Live Qt UI introspection and automation for AI agents.
> L5: qt-commander links a small in-process runtime into a Qt application, exposes
> L7: an MCP server. Queries are evaluated in the target process every time; there

## 星数曲线

```mermaid
xychart-beta
    title "tiefeiyu/qt-commander 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-13", "2026-12-19", "2026-12-20"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-03 10 → 2026-12-20 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `ccc7f0984f52` · [字段定义](../../DATASET.md)*
