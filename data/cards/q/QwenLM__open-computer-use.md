# QwenLM/open-computer-use

⭐ 342 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/QwenLM/open-computer-use) · 组织维护 · 中文 README

**为 AI agent 提供桌面与浏览器控制的 MCP 运行时与 SDK**

从 Qwen Code 中抽取的 0.28 开发快照，包含原生桌面驱动（cua-driver）、TypeScript/Python SDK、持久化 JavaScript MCP 服务器和 Chrome 扩展，可独立于 Qwen Code 运行。桌面控制通过操作系统辅助功能 API 实现，覆盖 macOS、Windows 与 Linux X11/XWayland（不支持原生 Wayland）。需从源码构建，依赖 Node.js 22、Rust、Python 3 与各平台 C/C++ 工具链；发布包与浏览器注册在部分平台尚不完整。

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

- 提供 cua-driver 桌面运行时、CLI 与 MCP 入口
- TypeScript 与 Python 两套 SDK（@qwen-code/cua-sdk、cua-driver Python）
- 持久化 JavaScript MCP 服务器提供 js/js_reset 工具
- Chrome 扩展与 native messaging host 提供 Browser Use 能力

## 适用场景

- 为 Qwen Code 或任意 MCP 客户端接入桌面控制能力
- 通过 SDK 开发自动化操作 macOS/Linux/Windows 的 agent 工具
- 让 agent 通过 Chrome 扩展执行浏览器操作

## 场景标签

`GUI 自动化` `浏览器自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: Computer Use and Browser Use runtimes for AI agents. This repository contains
> L51: After building, configure any stdio MCP client with the absolute Node executable

## 星数曲线

```mermaid
xychart-beta
    title "QwenLM/open-computer-use 星数(近 22 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 303 --> 342
    line [306, 312, 315, 318, 319, 320, 321, 320, 321, 322, 323, 326, 325, 327, 328, 332, 334, 336, 337, 338, 339, 339]
```

2026-11-08 306 → 2026-12-08 339（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `6e5e26f3d42e` · [字段定义](../../DATASET.md)*
