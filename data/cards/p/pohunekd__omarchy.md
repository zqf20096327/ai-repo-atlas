# pohunekd/omarchy

⭐ 3 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/pohunekd/omarchy) · [官网](https://pohunek.dev) · 个人维护

**Omarchy 栏组件：集中查看并接入多机编码 agent 会话**

面向 Omarchy（Hyprland/Quickshell）桌面的栏插件，作为 pohunek CLI/守护进程的客户端：在系统栏汇总本机及 NetBird/Tailscale 网络上各主机的编码 agent 会话，把等待审批的会话置顶并弹出通知，点击即接入真实终端（detach 后 agent 继续运行）；支持按状态/分组浏览、模糊搜索新建会话、发送首条提示词，以及覆盖 Hyprland 快捷键、hooks、profiles 等改动的一步撤销。支持 Claude Code、Codex、Hermes、Pi 等 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Needs you 优先排序：等待审批/提问的会话置顶并桌面通知
- 多主机统一列表：本机与其他 Omarchy 机器、pohunek 守护进程并排展示
- 一键接入真实终端，Ctrl+] detach 后 agent 保持运行
- Undo onboarding 逐步列出并可撤销引导期间写入的内容

## 适用场景

- 在多台机器上跑编码 agent，统一查看哪个在等我审批
- 不进 CLI 就能新建 agent 会话并写下首条提示词
- 把 agent 会话分组管理并与桌面/Android 伴侣同步分组

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  Every coding agent on every machine, one keypress away in your Omarchy bar.
> L10:  Omarchy bar widget
> L78: agent session alive in a durable terminal on its own machine and knows when one

## 星数曲线

```mermaid
xychart-beta
    title "pohunekd/omarchy 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `1259b4ffbfb3` · [字段定义](../../DATASET.md)*
