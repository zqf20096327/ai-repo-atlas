# Cassiiopeia/gbrain-dock

⭐ 3 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Cassiiopeia/gbrain-dock) · [官网](https://cassiiopeia.github.io/gbrain-dock/) · 个人维护

**一键部署本地 AI 记忆库，连接各编码工具共享记忆**

把 gbrain 知识库打包成 Windows/macOS 一键安装器：下载 bun 运行时、安装 gbrain、拉取本地 embedding 模型、在 127.0.0.1 启动 gbrain 服务，并每 5 分钟检查修复。自动发现本机的 Claude Code、Codex、Cursor、Antigravity、omp、pi 配置并写入 MCP 连接，保存并后台摘要 AI 工具会话，索引 ~/gbrain 文档夹。API key 经 DPAPI/Keychain 存储，支持代理/CA/镜像设置，可在封闭网络运行；暂无 Linux 版，本机不托管团队 brain。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键安装 gbrain 服务与本地 embedding 模型，每 5 分钟自检修复
- 自动发现并 MCP 接入 Claude Code/Codex/Cursor/Antigravity/omp/pi，可断开还原
- 会话自动保存与后台摘要，支持导入历史 CLI 对话
- API key 经 DPAPI/Keychain 加密存储，支持代理、CA 与镜像配置

## 适用场景

- 让本机多个 AI 编码工具共享同一份本地笔记与会话记忆
- 在封闭/受限网络环境部署本地知识库
- 把以前的 CLI 对话导入个人知识库统一检索

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L72: |AI tools|Connects only the Claude Code, Codex, Antigravity, Cursor, omp and pi profiles you tick|
> L116: First setup asks for no model and no key. gbrain's keyword and graph search work without one, and your own Claude 

## 星数曲线

```mermaid
xychart-beta
    title "Cassiiopeia/gbrain-dock 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `494da56fddc8` · [字段定义](../../DATASET.md)*
