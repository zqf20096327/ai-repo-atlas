# ramigb/ramiwebdaw

⭐ 11 · Rust · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/ramigb/ramiwebdaw) · [官网](https://ramigb.github.io/ramiwebdaw/) · 个人维护

**探索式本地优先音乐工作站：保留每次尝试并支持 AI agent 协作**

Rust + Tauri 构建的 hip hop/电子音乐 DAW，本地优先。核心机制：pattern/clip 保存多套备选方案并可即时切换、完整历史可回溯、类 Git 分支与合并、内嵌 Pandora 效果器编程语言（参数即旋钮、沙箱执行）。所有核心操作都是 Rust Command，自动生成 agent 工具与 MCP 工具；内置聊天支持自带 API key 或本地 OpenAI 兼容服务。Windows 安装包优先，macOS 仅 Apple Silicon，项目文件格式仍会变动，作者声明为实验性早期项目（0.1.0）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个操作同时是 UI 命令、agent 工具与 MCP 工具，无 UI-only 功能
- Pandora 效果器语言：live coding、沙箱与 op 预算，agent 可编写/编译/试听效果
- 分支、合并、历史回溯与 CRDT 多人同步
- 本地 AI 功能（样本语义搜索、分轨、哼唱转音符）全部可选且在本机运行

## 适用场景

- 制作 hip hop/电子音乐时保留并对比多个编曲想法
- 通过对话让 AI agent 生成节拍并一键撤销
- 与朋友通过邀请链接进行 P2P 协作编曲
- 用 Pandora 语言编写自定义音频效果器

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L34: - **Bring an agent, or don't.** Every button you press is also a tool an AI agent can call. Same commands, same und
> L80: - **One command layer.** Every action is a `Command` in the Rust core. Each one turns into an agent tool and an MCP
> L107: **Local AI (all optional, all on your machine)**

## 星数曲线

```mermaid
xychart-beta
    title "ramigb/ramiwebdaw 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 6 --> 12
    line [7, 8, 9, 10, 11, 11]
```

2026-12-03 7 → 2027-01-01 11（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `ecec71a73738` · [字段定义](../../DATASET.md)*
