# coolight7/agentxx

⭐ 11 · C++ · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/coolight7/agentxx) · 个人维护 · 中文 README

**C++ 实现的低内存占用 Agent 运行时，可独立运行或嵌入 App**

以 C++ 协程异步实现的 AI Agent 程序/动态库：内置文件读写、命令执行、任务规划、RAG 分块、codegraph 代码符号分析等工具，支持 Sub-Agent、MCP client/server、ACP/A2A server、Websocket API 与 FFI 嵌入。通过 C ABI 插件接口扩展，已内置 QQ 聊天机器人、屏幕截取、键鼠控制等插件。官方在 Releases 发布多平台编译产物（Windows/Linux/macOS/iOS/Android），README 给出各目标与插件的体积、内存占用实测表；GUI 客户端尚未实现，由计划中的 Lumenxx 承担。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- C++ 协程异步实现，编译为单程序/动态库，仅依赖系统库
- 多 Agent/Sub-Agent、异步后台任务、中断恢复与 HITL
- MCP client/server、ACP/A2A server、FFI 与 C ABI 插件接口
- 内置 codegraph、RAG 分块、QQ 聊天机器人等插件

## 适用场景

- 在低配手机/电脑上运行 Code Agent 做开发辅助
- 通过 FFI 把 Agent 能力嵌入自有 App
- 把 Agent 接入 QQ 群自动处理用户问题
- 作为 MCP/ACP server 供其他客户端调用

## 场景标签

`Agent 框架` `多智能体` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L15: - C++ 协程异步实现的 AI Agent，可编译为`单程序、动态库`直接启动使用。内存占用和程序包体积小、摆脱了庞大的 动态库、python、js 等依赖，可在普通性能的手机、电脑等设备上高效运行
> L16: - 目标支持嵌入App辅助扩展实现高性能的Agent功能，顺带实现 cli/TUI 的 Code Agent; GUI客户端计划将由Lumenxx支持，并实现 音视频处理、自动化控制 等 Agent
> L201: - ✅**MCP支持**
> L288: ### FFI动态库接口

## 星数曲线

```mermaid
xychart-beta
    title "coolight7/agentxx 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-26", "2026-12-27"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-03 10 → 2026-12-27 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `433d9ca04cab` · [字段定义](../../DATASET.md)*
