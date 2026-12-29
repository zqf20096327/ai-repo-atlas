# QwenLM/open-computer-use

⭐ 392 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/QwenLM/open-computer-use) · 组织维护 · 中文 README

**面向 AI agent 的桌面/浏览器控制运行时（MCP 服务与 SDK）**

从 Qwen Code 0.28 开发快照中抽取的 Computer Use 与 Browser Use 运行时集合，包含原生桌面驱动（cua-driver）、TypeScript/Python SDK、持久化 JavaScript MCP 服务器和 Chrome 扩展，可独立于 Qwen Code 运行。通过操作系统辅助功能 API 控制 macOS、Linux 与 Windows 桌面；需从源码构建（Node.js 22+、Rust、Python 3、各平台 C/C++ 编译工具链）。桌面访问依赖系统权限，Wayland 原生不支持，且该快照存在未解决的 macOS 原生崩溃问题。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 提供桌面驱动、TypeScript/Python SDK、MCP 服务器与 Chrome 扩展四类组件
- 通过辅助功能 API 控制 macOS/Windows/Linux X11 桌面
- 任何 stdio MCP 客户端均可连接，可脱离 Qwen Code 独立运行
- npm 包名与扩展身份保持不变以兼容既有消费者

## 适用场景

- 让支持 MCP 的 agent 控制本地桌面执行操作
- 为 agent 集成 Computer Use 或 Browser Use SDK
- 配合 Chrome 扩展实现浏览器自动化

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Computer Use and Browser Use runtimes for AI agents. This repository contains
> L6: the native desktop driver, TypeScript and Python SDKs, a persistent JavaScript
> L7: MCP server, and the Chrome extension. They can run independently of Qwen Code.

## 星数曲线

```mermaid
xychart-beta
    title "QwenLM/open-computer-use 星数(近 24 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-29"]
    y-axis "stars" 322 --> 398
    line [328, 332, 334, 336, 337, 338, 339, 342, 351, 358, 363, 369, 372, 376, 377, 374, 376, 380, 382, 384, 389, 390, 392, 392]
```

2026-11-30 328 → 2026-12-29 392（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `47aa88b2c449` · [字段定义](../../DATASET.md)*
