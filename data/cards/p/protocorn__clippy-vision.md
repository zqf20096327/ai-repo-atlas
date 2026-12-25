# protocorn/clippy-vision

⭐ 63 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/protocorn/clippy-vision) · [官网](https://github.com/protocorn/clippy-vision/releases/latest) · 个人维护

**本地屏幕活动记忆助手：记录并供 MCP 客户端提问**

基于 Electron 的桌面应用，捕获前台窗口、剪贴板、输入指标与截图，在本地完成摘要与存储，形成可搜索的活动历史与时间线；用户通过 MCP 客户端（Cursor、Claude Desktop、VS Code、LM Studio 等）向其提问过往活动。捕获、摘要、存储均在本地运行，无云端处理；提供捕获暂停、活动删除与尽力脱敏。Windows 提供安装包，macOS 为 1.3.1 旧版，Linux 为实验性且仅 X11；需系统 Python 3.11+（未随安装包捆绑）。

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

- 捕获、摘要与存储全部本地运行，无可云端处理
- 通过 MCP 协议接入 Cursor、Claude Desktop、VS Code 等客户端
- 可搜索的活动历史与时间线，支持暂停捕获与删除记录
- 隐私浏览器检测与密码字段脱敏（尽力而为）

## 适用场景

- 回忆之前在电脑上看过、做过的工作内容
- 查找昨天浏览过的页面或终端里出现过的报错
- 需要屏幕活动记录但不想数据上传云端

## 场景标签

`RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Clippy Vision watches your work on this computer, stores a searchable activity history locally, and lets you ask abo
> L93: - Capture, summarization, and storage run locally on this computer.

## 星数曲线

```mermaid
xychart-beta
    title "protocorn/clippy-vision 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-24", "2026-12-25"]
    y-axis "stars" 47 --> 64
    line [48, 50, 58, 60, 62, 63, 63]
```

2026-11-26 48 → 2026-12-25 63（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6743fda5eac5` · [字段定义](../../DATASET.md)*
