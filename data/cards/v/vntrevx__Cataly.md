# vntrevx/Cataly

⭐ 45 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/vntrevx/Cataly) · [官网](https://cataly.dev) · 个人维护

**在 Discord/Telegram/Slack 中远程驱动本机 OMP 编码代理的桥接程序**

Cataly 是一个在用户自己的机器上运行的单进程 hub，把 Discord、Telegram 或 Slack 中的聊天消息转发给用户已安装的 OMP（要求 19.1.1 以上）编码代理会话执行，结果、文件与截图回传到聊天室。提供权限审批卡片、自动刷新的运维面板、语音通话（经 Twilio 或韩国运营商线路，默认关闭）、跨机器 SSH 执行、GitHub 仓库与 PR 任务、签名校验的单二进制自更新与回滚。以 npm/Bun 包、install.sh 脚本和 Windows 安装程序分发，MIT 许可。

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

- 在聊天平台远程操作本机 OMP 会话，危险操作需用户审批卡片确认
- 自动更新的 #cataly-ops 运维面板：主机负载、会话、provider 用量
- 经自有 Twilio/韩国070线路发起语音通话，含每日时长与费用上限
- 运行未打补丁的原版 OMP，每个新 OMP 版本经过兼容测试

## 适用场景

- 通过手机上的 Discord 远程指挥家里机器上的编码代理干活
- 代理遇到需要授权的操作时收到审批卡片再放行
- 在语音频道直接对话代理，或让它在关键问题上打电话找我确认
- 把任务分配到另一台自己的机器上执行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  Cataly is one small program that puts your own OMP on
> L79: 2. **Your OMP does the work.** Cataly answers through one long-running OMP session.
> L43: - **OMP as it ships.** Cataly runs stock OMP with no patches, so OMP updates reach

## 星数曲线

```mermaid
xychart-beta
    title "vntrevx/Cataly 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-25", "2027-01-02"]
    y-axis "stars" 42 --> 46
    line [43, 45, 45]
```

2026-12-23 43 → 2027-01-02 45（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e72b348244be` · [字段定义](../../DATASET.md)*
