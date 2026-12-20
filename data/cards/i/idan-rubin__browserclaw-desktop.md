# idan-rubin/browserclaw-desktop

⭐ 3 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/idan-rubin/browserclaw-desktop) · 个人维护

**给编码 agent 的桌面浏览器：共享登录页或独立窗口受控操作**

基于 Electron 的桌面浏览器，为已使用的编码 agent 提供浏览器能力：通过 stdio 上的本地 MCP 服务器连接 agent（应用自身不需要 API key，模型由 agent 侧提供）。两种模式——把登录页面的只读文本副本分享给 agent（带预览审批、临时会话、弹出/下载拦截）；或打开独立的 agent 浏览器窗口，支持 Take control/Hand back 双向切换。需 Node.js 22+，提供签名 DMG 安装包，也可从源码运行。暂不支持 Intel Mac 与 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过本地 MCP（stdio）连接现有编码 agent，应用无需 API key
- 登录页只读分享：预览审批文本副本，临时会话并拦截弹窗/下载/权限
- agent 独立浏览器窗口，支持 Take control / Hand back 切换控制权
- 支持 Chrome Web Store 扩展安装（个人窗口内）

## 适用场景

- 让 agent 读取已登录页面上的信息（如发票金额）
- 让 agent 在独立窗口中点击、输入、导航完成任务
- 在个人浏览与 agent 操作间随时接管/交还页面控制权

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L30: You need Node.js 22 or later and an agent that can start a local Model Context Protocol (MCP) server over stdio. Th
> L62: 1. Connect your agent. In the project where you run it, install the library with `npm install browserclaw`. The age

## 星数曲线

```mermaid
xychart-beta
    title "idan-rubin/browserclaw-desktop 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b8d9b4284a56` · [字段定义](../../DATASET.md)*
