# Perfee123/BlackBoxRecorder

⭐ 6 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Perfee123/BlackBoxRecorder) · 个人维护

**AI 编码 agent 的本地**

面向 AI 辅助开发场景的本地记录工具：以 Windows 桌面应用（Tauri v2）与 `bbr` CLI 共享同一 SQLite 存储，记录工具调用、文件变更、Git 状态与校验点，提供 Flight Recorder 事件流、Guardian 安全发现报告、选择性文件恢复、只读 Git 概览、MCP 服务器管理与流量统计。支持 Codex、Claude Code、Cursor 等客户端的 JSONL/hook 采集，敏感内容用 DPAPI + AES-256-GCM 加密，无云同步与遥测。Beta 阶段仅支持 Windows 10/11 x64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地记录 AI agent 会话：事件流、校验点与统一 diff 快照
- Guardian 安全中心输出可解释的验证报告与 Proof of Work
- MCP Manager：服务器注册、权限、流量与拓扑图
- 选择性恢复：路径校验、BLAKE3 哈希检查与安全副本

## 适用场景

- AI 辅助编码后测试失败，回溯是哪次改动引入
- 调试 agent 工具调用与 MCP 流量
- 从校验点选择性恢复被 AI 修改的文件

## 场景标签

 · 领域:开发者工具/AI 编码辅助

## 证据(README 行号)

> L5:  The open-source flight recorder for AI-assisted development.
> L66: |**MCP Manager**|Registered and Discovered server views with client/transport filters, organized detail tabs (`Over
> L180: Run `bbr client capabilities` to inspect exact adapter support. BlackBox Recorder is an independent open-source pr

## 星数曲线

```mermaid
xychart-beta
    title "Perfee123/BlackBoxRecorder 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2027-01-01 6 → 2027-01-02 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `30a10101bffd` · [字段定义](../../DATASET.md)*
