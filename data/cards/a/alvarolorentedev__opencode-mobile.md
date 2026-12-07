# alvarolorentedev/opencode-mobile

⭐ 390 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/alvarolorentedev/opencode-mobile) · [官网](https://getopencode.app/) · 个人维护

**为已用 OpenCode 的开发者提供移动端管理 agent 会话的客户端**

连接自托管 OpenCode 服务器的移动客户端（社区独立构建，非官方产品）：在手机上选择项目、worktree、agent 与模型并发送提示，实时查看推理、工具调用、shell 输出与补丁，审批权限请求、检查 diff、使用终端，支持语音听写与免提对话模式，可配置 providers、模型、MCP 服务器与插件。代码保留在运行 OpenCode 的主机上，通过 LAN/VPN/HTTPS 隧道连接，配额链接一次性有效并 30 天过期。Android 提供 Google Play 与 APK，iOS 走 TestFlight。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手机上运行、fork、回滚 OpenCode 会话并实时查看工具调用与补丁
- 审批权限请求、检查 diff、浏览文件、打开终端
- 语音听写提示、朗读回复与免提对话模式
- 多服务器保存与 QR 扫码配对，连接有效期 30 天

## 适用场景

- 离开电脑时在手机上跟进并引导 OpenCode agent 任务
- 在外出时审批 agent 的权限请求并 review 代码改动
- 通过 VPN 或 HTTPS 隧道远程访问自己主机上的 OpenCode

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L23: OpenCode Mobile is an independent, community-built mobile companion for OpenCode.
> L41: - **Run sessions from your phone** — pick a project, worktree, agent, and model, then send, fork, or revert prompts
> L43: - **Approve, review, and edit** — answer permission requests, inspect diffs, browse files, and open terminals.

## 星数曲线

```mermaid
xychart-beta
    title "alvarolorentedev/opencode-mobile 星数(近 23 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 277 --> 400
    line [287, 341, 343, 346, 353, 357, 361, 363, 367, 368, 370, 371, 373, 374, 382, 380, 382, 383, 385, 387, 388, 389, 390]
```

2026-11-07 287 → 2026-12-07 390（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `16dbe6d18f4f` · [字段定义](../../DATASET.md)*
