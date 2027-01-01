# eliasbenb/pi-vscode-agent

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/eliasbenb/pi-vscode-agent) · [官网](https://marketplace.visualstudio.com/items?itemName=eliasbenb.pi-vscode-agent) · 个人维护

**VS Code 扩展：把 Pi 接入原生 Chat 侧栏与 Agents 窗口**

一个将 Pi 接入 VS Code 原生 Chat 功能的扩展：VS Code 负责呈现会话、工具调用与历史，扩展内的 pi-ahp 把该 UI 连接到 Pi 主机，Pi 使用用户既有 profile 并在项目所在位置（本地、WSL、Dev Container、Remote SSH）运行工具。每个工作区有独立 Pi host 与聊天历史，桌面与各主机间的 profile 双向同步。功能矩阵逐项标明支持程度，如原生指令选择器、子代理选择、每轮文件 diff 等不支持。要求 VS Code Desktop 1.149+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 pi-ahp 把 Pi 连入 VS Code 原生 Chat 侧栏与 Agents 窗口
- 支持本地/WSL/Dev Container/Remote SSH 四种运行环境
- 工作区级聊天隔离与桌面-主机 profile 双向同步（JSON 按顶层键合并）
- 支持流式回复、推理显示、工具调用、检查点恢复与自动压缩

## 适用场景

- 在 VS Code 原生 Chat UI 中使用已有的 Pi profile 与聊天记录
- 在 WSL 或远程主机项目中通过 Chat 界面运行 Pi 工具
- 在 Agents 窗口中添加多个远程工作区 Pi 主机

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: This extension integrates Pi with VS Code's native Chat functionality. VS Code shows the conversation, tool calls, a
> L16: |-----------------------------------|:-----:|----------------------------------------------------------------------

## 星数曲线

```mermaid
xychart-beta
    title "eliasbenb/pi-vscode-agent 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `7d80c0224189` · [字段定义](../../DATASET.md)*
