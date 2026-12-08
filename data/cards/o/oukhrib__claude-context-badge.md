# oukhrib/claude-context-badge

⭐ 4 · Go · MIT · 推送 2026-12-06 · [GitHub](https://github.com/oukhrib/claude-context-badge) · [官网](https://oukhrib.com?utm_source=claude-context-badge) · 个人维护

**为 Claude Code 会话在侧边栏显示上下文与空闲时长**

一个非官方的 macOS 菜单栏 / Linux 托盘应用：读取 Claude Code 本地 transcript 与会话文件，在 Claude 桌面应用侧边栏为每个会话叠加徽章，显示上下文 token 数与空闲时长，按紧迫度着色；空闲超 30 分钟时显示 prompt cache 到期提示卡。以单个自包含二进制分发（无需 Python/Node 运行时），每 30 秒刷新，数据仅本机处理、无网络请求，不支持 Windows，需重启 Claude 桌面应用生效。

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

- 读取 Claude Code transcript 计算各会话 token 用量与空闲时长，按紧迫度四级着色
- prompt cache 到期提示卡与 /compact 决策参考
- 单自包含二进制，本地运行、数据不出本机
- 提供 CLI（status/patch/restore）与自定义 badge.js，可自建（Go 1.24+）

## 适用场景

- 在发消息前判断 Claude Code 会话上下文是否过大、是否该 /compact
- 利用 prompt cache 仍然有效的时间窗口恢复会话以降低成本
- 同时使用多个 Claude 桌面应用数据文件夹时统一查看会话状态

## 场景标签

 · 领域:开发者工具/LLM 会话辅助

## 证据(README 行号)

> L5:  See the context size and idle time of every Claude Code session, right in the Claude desktop app sidebar.
> L19: The Claude desktop app doesn't show how big a session's context is or how long it has been idle. **Context Badge** 
> L23: - **Context size per session**: the tokens in the conversation's latest turn (`290k`), read from Claude Code's own 

## 星数曲线

```mermaid
xychart-beta
    title "oukhrib/claude-context-badge 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-08"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-03 3 → 2026-12-08 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `1d0bc71b502f` · [字段定义](../../DATASET.md)*
