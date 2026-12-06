# anycode-ade/anycode

⭐ 63 · TypeScript · Apache-2.0 · 推送 2026-11-15 · [GitHub](https://github.com/anycode-ade/anycode) · [官网](https://anycode-ade.github.io/anycode/) · 组织维护

**多设备协作的 Web 编辑器平台，供人与 AI agent 共同开发**

一个本地或远程运行的 Web 平台，提供基于 tree-sitter 的代码编辑器、LSP 支持、文件系统与终端集成、Git 操作和 Markdown/Mermaid 预览；通过 Agent Client Protocol（ACP）接入 AI agent，支持工具调用流式展示、历史回退、会话恢复与权限控制。提供 Tauri 桌面应用（macOS/Windows/Linux 安装包）与 CLI/服务器部署方式，可通过访问令牌保护远程访问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 tree-sitter/web-tree-sitter 的编辑器内核与 LSP 集成
- ACP 协议接入多种 AI agent，含工具调用流、撤销与权限模式
- WebSocket 后端支持远程文件编辑与集成终端
- 提供桌面安装包与 shell 脚本安装的 CLI/服务器形态

## 适用场景

- 在桌面/移动/VR 等多设备上访问同一开发环境
- 让 Codex、Claude Code 等 agent 与人协作改代码
- 在远程服务器上部署带令牌保护的编码工作区

## 场景标签

 · 领域:开发工具/编辑器

## 证据(README 行号)

> L8: **anycode** is a web platform where people and agents build together. Run it locally or remotely and work from any d
> L16: - **LSP integration**: LSP support for intelligent code completion, go-to-definition, hover information and real-ti
> L24: - **ACP integration**: Agent Client Protocol (ACP) support for seamless integration with AI agents, including tool-

## 星数曲线

```mermaid
xychart-beta
    title "anycode-ade/anycode 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-15", "2026-11-16", "2026-11-20", "2026-12-06"]
    y-axis "stars" 57 --> 64
    line [58, 60, 61, 62, 63, 63]
```

2026-11-06 58 → 2026-12-06 63（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `a49c06ea0a5e` · [字段定义](../../DATASET.md)*
