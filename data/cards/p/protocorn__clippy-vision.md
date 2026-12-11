# protocorn/clippy-vision

⭐ 62 · Python · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/protocorn/clippy-vision) · [官网](https://github.com/protocorn/clippy-vision/releases/latest) · 个人维护

**本地屏幕活动记录助手：截图历史可被 MCP 客户端查询**

Electron 桌面应用，持续捕获前台窗口、剪贴板与截图，在本地生成摘要并构建可搜索的活动时间线；通过 MCP 协议向 Cursor、Claude Desktop、VS Code 等已连接客户端暴露工具，让用户以自然语言查询过去的屏幕活动。捕获、摘要与存储全部在本地运行，支持暂停捕获、删除记录与隐私浏览检测。提供 Windows/macOS 安装包（macOS 为上一版本），Linux 为 X11 实验性 AppImage；需系统 Python 3.11+ 且不捆绑。AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地捕获前台窗口、剪贴板与截图并生成摘要与长期记忆
- 通过 MCP 工具向已连接客户端暴露活动历史查询能力
- 时间线可查看、暂停捕获与删除已存活动
- 默认开启隐私浏览检测（Chrome/Edge/Brave/Firefox 等，覆盖范围有限）

## 适用场景

- 回忆之前在电脑上做过什么、看过哪些页面
- 在 Cursor/Claude Desktop 中以自然语言查询本地活动历史
- 不将屏幕数据上传云端的前提下获得可搜索的屏幕记忆

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: Clippy Vision watches your work on this computer, stores a searchable activity history locally, and lets you ask abo
> L84: - Searchable activity history across apps
> L93: - Capture, summarization, and storage run locally on this computer.

## 星数曲线

```mermaid
xychart-beta
    title "protocorn/clippy-vision 星数(近 11 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-11"]
    y-axis "stars" 18 --> 66
    line [22, 34, 40, 42, 43, 48, 50, 58, 60, 62, 62]
```

2026-11-12 22 → 2026-12-11 62（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `6f340fb2b514` · [字段定义](../../DATASET.md)*
