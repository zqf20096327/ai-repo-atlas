# srwebstudiobd/opencode-vscode

⭐ 3 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/srwebstudiobd/opencode-vscode) · 组织维护

**非官方 VS Code 客户端，连接 OpenCode 服务器管理 AI 会话**

SR Web Studio 开发的非官方 VS Code 扩展，在侧边栏提供 OpenCode V2 聊天面板；会话保存在 OpenCode 服务器上，关闭 VS Code 后仍继续运行。功能覆盖会话列表与标签页、运行中插话转向、编辑器原生 diff、只读终端、内联权限/提问、斜杠命令、MCP 面板、提示词润色与语音输入（本地离线 ASR 或 Soniox 云端）。需要 VS Code 1.144+ 与已安装的 OpenCode V2 CLI 及服务器；模型与配置全部来自用户自己的 OpenCode 设置，扩展不改动它们。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 会话驻留 OpenCode 服务器，跨设备与跨时间续接
- 编辑器集成：文件/图片在编辑器打开、编辑呈现为原生 VS Code diff
- 本地离线语音输入（NVIDIA Nemotron 3.5 ASR，约 29 种语言），可选 Soniox 云端引擎
- MCP 服务器面板、斜杠命令、子 agent 只读查看

## 适用场景

- 在 VS Code 里以聊天面板方式使用已有的 OpenCode 会话
- 在常驻服务器上运行 agent 任务，随处续接
- 通过语音口述提示词并自动润色后发送

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A chat panel for OpenCode V2 in the VS Code sidebar. Your sessions live on the OpenCode server, so they keep running
> L37: OpenCode stays in charge: models, providers, MCP servers, skills, agents and all configuration come from your OpenC
> L42: - OpenCode V2 installed, so the `opencode` command works. If it is missing, the panel shows how to install it. You 

## 星数曲线

```mermaid
xychart-beta
    title "srwebstudiobd/opencode-vscode 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-09"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-09 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `f07470a0b548` · [字段定义](../../DATASET.md)*
