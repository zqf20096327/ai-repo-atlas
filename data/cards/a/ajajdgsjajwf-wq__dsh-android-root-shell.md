# ajajdgsjajwf-wq/dsh-android-root-shell

⭐ 5 · JavaScript · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/ajajdgsjajwf-wq/dsh-android-root-shell) · 个人维护 · 中文 README

**给 AI 提供经审查的 Android root 命令通道的 Cordis 插件**

DSH（Cordis）插件，为 AI 提供_uid 0_的 Android 命令通道，由 Cordis 插件、root 守护进程（rootd-server）与本地审查服务三部分组成。守护进程执行任何命令前必须经插件审查服务审批，连不上即拒绝（fail-closed）；提供 strict/loose/none/custom 四种审查模板，AI 审查（OpenAI 兼容接口）判定 brick 与 risk，另含砖类正则拒绝、恒开的支付保护、信任卡、一次性审查票与审计日志。支持有 root 的 A 通道（Shizuku/Stellar）自动部署，无 root A 通道时用 Termux 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- root 守护进程强制审查，fail-closed，工具/直连/shim 均绕不过
- strict/loose/none/custom 审查模板与 AI brick/risk 判定
- 恒开的支付/银行类包名与路径保护
- 有 root 的 A 通道可由 AI 自动部署守护进程，无需 Termux

## 适用场景

- 让手机上的 AI 助手安全执行需要 root 的系统命令
- 拦截 AI 误操作导致的刷砖类命令
- 防止 AI 命令读取支付/银行类应用数据

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: 给模型一个 UID 0 的 Android 命令通道：Cordis 插件 + root 守护进程 + 本地审查服务。**守护进程在执行任何命令前都会向插件审查服务请求审查**——`android_root` 工具、token 直连、
> L13: - 需要 **DSH 0.3.0-rc.1 及以上**（`engines.dsh: ^0.3.0-rc.1`），对应 **DSH Go 1.9 及以上 / 2.0**。

## 星数曲线

```mermaid
xychart-beta
    title "ajajdgsjajwf-wq/dsh-android-root-shell 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-25 3 → 2026-12-30 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `1781aa7e8e4f` · [字段定义](../../DATASET.md)*
