# greenlogs/aseprite-mcp-live

⭐ 24 · Python · MIT · 推送 2026-10-31 · [GitHub](https://github.com/greenlogs/aseprite-mcp-live) · 个人维护 · 中文 README

**让 AI agent 通过 MCP 实时读写 Aseprite 画布协作像素画**

一个 MCP 服务器，将支持 MCP 的客户端（如 Codex、ClaudeCode 等 Agent）与 Aseprite 连接，实时读取和编辑未保存画布、返回 PNG 预览、撤销重做及可选基础动画，同时保留上游 CLI 磁盘文件批处理能力。架构上 Python 服务经 stdio 与客户端通信，Lua 扩展经本机 WebSocket 编辑内存文档。需自行安装 Aseprite 1.3+ 与配套扩展，仅支持本机回环连接，编辑不自动保存，仅验证过 Windows 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时读取和编辑已打开的未保存画布，绑定文档与修订
- 预览以 PNG 图片返回给支持图片内容的 MCP 客户端
- 可选动画能力集：帧增删、帧时长与动画标签管理
- 保留上游 116 个 CLI 磁盘文件工具用于批处理

## 适用场景

- 让 AI agent 在同一文档中与我协作绘制像素画
- 实时预览 AI 生成的场景或物品绘制结果
- 用 CLI 工具批量处理磁盘上的像素图文件

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: Aseprite MCP 将支持 MCP 的客户端如`Codex`，`CluadeCode`，`DeepseekHarness`等Agent与 Aseprite 连接起来，支持`实时`读取和编辑未保存画布、图片预览、撤销重做及可选
> L150: Python MCP 服务通过 stdio 与客户端通信；Lua 扩展通过本机 WebSocket 连接服务，编辑 Aseprite 中的内存文档。实时编辑绑定明确的文档与修订，切换活动窗口不会改变操作目标。

## 星数曲线

```mermaid
xychart-beta
    title "greenlogs/aseprite-mcp-live 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 16 --> 25
    line [17, 20, 21, 22, 23, 24, 24]
```

2026-12-04 17 → 2027-01-02 24（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e7df986c4aa7` · [字段定义](../../DATASET.md)*
