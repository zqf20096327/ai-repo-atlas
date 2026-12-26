# parkth1026/ssh-easy-link

⭐ 4 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/parkth1026/ssh-easy-link) · 个人维护 · 中文 README

**为 AI agent 配置免密 SSH 的配对工具**

单可执行文件工具，内置本地 Web UI，引导用户在运行 agent 的本机与远程计算机之间配对：安装公钥、记录 host key 到 known_hosts、写入 ~/.ssh/config 别名，并校验 SSH 配置、网络、host key 与公钥登录。配对完成后 agent 可直接用 ssh <名称> 执行远程任务，无需额外 agent skill；提供 CLI 与 agent 管理指南，支持撤销公钥收回访问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Web UI 引导式配对，写入 ssh config 别名
- 配对后 agent 直接用 ssh 别名执行远程任务，无需额外 agent skill
- 单可执行文件，内置 Web UI，跨 Windows/macOS/Linux
- 公钥撤销流程与密钥备份管理

## 适用场景

- 让编码 agent 按名称在远程构建机上执行检查任务
- 批量给多台机器配置免密 SSH 供 agent 使用
- 给 agent 使用专用受限账户远程访问服务器

## 场景标签

 · 领域:开发运维/SSH 工具

## 证据(README 行号)

> L5: **Set up passwordless SSH for your AI agent.** Pair two computers in a local web form. Give the remote computer a na
> L57: The app installs your public key on the remote computer, records the host key in `known_hosts` and writes the alias

## 星数曲线

```mermaid
xychart-beta
    title "parkth1026/ssh-easy-link 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-26"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-17 4 → 2026-12-26 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `dd5886e32173` · [字段定义](../../DATASET.md)*
