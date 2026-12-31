# yaroshevych/bypass

⭐ 28 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/yaroshevych/bypass) · 个人维护

**终端优先的 KeePass 密码管理器，含离线 Web 客户端与 agent 密钥注入**

本地优先的 KeePass (KDBX) 密钥管理工具，含两个客户端：TUI 提供主题、键盘/鼠标操作、命令面板的密码库管理界面；单文件 HTML 的离线 Web 客户端可在浏览器查看并编辑密码库。关键机制是 agent 集成：通过 bypass:// 引用与 bypass run 命令，将密钥以环境变量注入 agent 执行的脚本，需在 TUI 中逐次批准或按 agent 身份授予会话级权限，令牌不进入提示词或命令行。保存前自动创建加密备份并保留最近五份；依赖 gokeepasslib/kdbxweb 等开源库实现加密。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TUI 支持 10 种主题、完整键盘/鼠标操作与命令面板
- bypass run 以环境变量向 agent 脚本注入密钥，带审批与按 agent 的会话权限
- 单文件 HTML 的离线 Web 客户端，可查看/编辑/另存 KDBX
- 每次保存前自动创建加密备份并保留最近五份

## 适用场景

- 在终端中管理 KeePass 密码库
- 让 CI 或 agent 脚本安全取用部署密钥而不暴露明文
- 在无网络环境下用浏览器打开并编辑密码库

## 场景标签

 · 领域:安全/密码管理工具

## 证据(README 行号)

> L5: Bypass TUI: use your KeePass vaults from the terminal. Enjoy a modern, beautiful interface where each detail is craf
> L44: ### Let agents run commands that need secrets
> L63: Approve once or grant an agent identity access to those fields until the vault

## 星数曲线

```mermaid
xychart-beta
    title "yaroshevych/bypass 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-18", "2026-12-19", "2026-12-31"]
    y-axis "stars" 23 --> 29
    line [24, 26, 27, 28, 28]
```

2026-12-02 24 → 2026-12-31 28（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `84b65804d669` · [字段定义](../../DATASET.md)*
