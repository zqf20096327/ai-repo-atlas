# zhiyuanvision-lang/WarmPass

⭐ 4 · JavaScript · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/zhiyuanvision-lang/WarmPass) · [官网](https://www.zhiyuanv.com/warmpass.html) · 组织维护 · 中文 README

**让编码 Agent 之间本地交接会话摘要的 MCP 工具**

WarmPass 读取本机上前一编码 Agent 的会话日志（只读），将其压缩为不超过 1,500 token 的交接胶囊，包含当前目标、已定决策、失败尝试、未提交文件与下一步；日志解析与蒸馏全部本地完成，胶囊生成前自动抹除密文。以 MCP server、CLI 安装器与 VS Code 扩展三种形式分发，支持 Cursor、Claude Code、Codex、DeepSeek Harness、VS Code、Antigravity 六种宿主间任意方向切换，提供并行会话列表与按编号恢复流程。功能为 7 天试用制，之后一次性买断 Pro。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨 6 个宿主的只读会话日志读取与胶囊交接
- 胶囊上限 1,500 token，本地解析，密文自动抹除
- 并行会话编号卡片，按编号或短 ID 恢复并携带 focus 目标
- ML 负指标守卫：标记指标回归与 NaN/Inf 发散

## 适用场景

- 触发 429 限流或配额用尽后把任务切到另一个编码 Agent
- 在同一仓库并行开多个 AI 会话，互不混淆地接续工作
- 避免粘贴整段旧对话占用新 Agent 的上下文窗口

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: WarmPass reads the previous agent's session log on your computer (read-only) and hands the new agent a capsule of w
> L25: Works across **Cursor**, **Claude Code**, **Codex**, **DeepSeek Harness (`dsh`)**, **VS Code**, and **Google Antigr
> L94: - **Pull-Based 6-Host Rescue**: Reads local session logs read-only across Cursor, Claude Code, Codex, `dsh`, VS Cod


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `1524c553d069` · [字段定义](../../DATASET.md)*
