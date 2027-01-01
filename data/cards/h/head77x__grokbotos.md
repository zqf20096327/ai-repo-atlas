# head77x/grokbotos

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/head77x/grokbotos) · 个人维护

**内嵌 Grok Bot 并由其控制硬件的 Fedora bootc Linux 操作系统**

一个基于 Fedora bootc 镜像的 Linux 发行版，启动后直接进入内置的 Grok Bot Linux 应用（0.71.2，amd64/arm64），桌面环境为 sway，无桌面图标，配边缘停靠栏、fuzzel 启动器与快捷键体系。守护进程 `grokbotd` 以 JSON Schema 形式提供只读 OS API（system.info、windows.list、power.status 等方法），经 unix socket、本地 HTTP(127.0.0.1:7311)、`grokbot-os` CLI 与 MCP stdio 服务器访问，Web origin 默认拒绝并记录审计日志。更新与回滚以镜像为单位（bootc upgrade/rollback）。状态为预览版，尚无公开安装 ISO，实机硬件未验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- boot straight into bundled Grok Bot Linux app (0.71.2, amd64/arm64)
- Fedora bootc 镜像：`bootc switch/upgrade/rollback` 镜像级更新与回滚
- 只读 OS API：unix socket、本地 HTTP、CLI、MCP stdio 四种访问通道，默认拒绝 Web origin 并留审计日志
- 安装目标磁盘会被整盘擦除；提供工厂重置命令

## 适用场景

- 在 VM 里体验以 Grok Bot 为中心的桌面操作系统
- 通过 OS API/CLI 以机器可读方式查询窗口、工作区与电源网络状态
- 用 bootc 镜像方式安装并滚动更新一台专用 Linux 机器

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: **An operating system for SI, with Grok Bot built in and in control of the hardware**
> L19: **English.** Grok Bot OS is an open-source project started by **head77x**, inspired by SpaceXSI's Grok Bot product.
> L25: - **로컬 OS API / Local OS API.** `grokbotd`가 OS 상태를 단일 JSON Schema로 노출한다. unix 소켓, `127.0.0.1:7311` HTTP, `grokbot-o

## 星数曲线

```mermaid
xychart-beta
    title "head77x/grokbotos 星数(近 5 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-22", "2026-12-31", "2027-01-01"]
    y-axis "stars" 13 --> 20
    line [14, 17, 18, 19, 19]
```

2026-12-06 14 → 2027-01-01 19（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a4844dbf182c` · [字段定义](../../DATASET.md)*
