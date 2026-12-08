# openxlings/xlings

⭐ 622 · C++ · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/openxlings/xlings) · [官网](https://index.xlings.org) · 组织维护 · 中文 README

**给开发者的通用包管理器：多版本并存、无 root、SubOS 隔离**

xlings 是通用包基础设施：以统一 xpkg 格式从官方/第三方/自托管索引安装二进制、脚本与配置，支持任意版本并存与切换，多环境共享同一份文件。核心机制 SubOS 提供命名环境，从 PATH 切换到带私有网络的 rootless 沙箱；面向 AI agent 提供 --agent-skill-doc、NDJSON 接口与 XLINGS_AGENT_MODE；self doctor --fix 可自检修复。附 Luban 子项目：一条命令创建 rootless Linux 用户态，可导出镜像或以机器模式启动。限制：macOS/Windows 上 --sandbox 不是安全边界。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意版本并存安装，use 随时切换活跃版本
- SubOS 命名环境：从 PATH 切换到带私有网络的 rootless 沙箱
- Agent-ready：--agent-skill-doc、NDJSON 接口、有意义退出码
- self doctor --fix 一次运行完成自检与修复

## 适用场景

- 同一台机器并存并切换多个 gcc/node 工具链不冲突
- 团队用 workspace 配置声明统一依赖版本
- 把 AI agent 或不可信代码隔离运行在沙箱里
- 无 root 环境创建并导出可启动的 Linux 系统镜像

## 场景标签

 · 领域:开发工具/包管理基础设施

## 证据(README 行号)

> L3:  Universal package infrastructure with OS-like SubOS isolation.
> L59: |**Agents**|`xlings subos exec`, exit codes that mean something, `XLINGS_AGENT_MODE=1`, and an NDJSON interface (`x

## 星数曲线

```mermaid
xychart-beta
    title "openxlings/xlings 星数(近 7 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-20", "2026-11-26", "2026-11-29", "2026-12-07", "2026-12-08"]
    y-axis "stars" 614 --> 623
    line [615, 616, 617, 618, 619, 622, 622]
```

2026-11-08 615 → 2026-12-08 622（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `57b915fabd86` · [字段定义](../../DATASET.md)*
