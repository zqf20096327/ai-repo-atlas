# openxlings/xlings

⭐ 622 · C++ · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/openxlings/xlings) · [官网](https://index.xlings.org) · 组织维护 · 中文 README

**多版本隔离的通用包管理器，为 agent 提供机器接口**

xlings 是一个跨 Linux/macOS/Windows 的通用包管理基础设施，通过 SubOS 概念实现环境隔离：任意数量版本可并存（如 gcc@16 与 gcc@11），项目级 xlings.toml/xlings.lock 锁定依赖，支持 rootless 沙箱。面向需要管理多工具链的开发者与 agent 场景，提供 --agent-skill-doc、NDJSON 接口、XLINGS_AGENT_MODE 等机器可读接口，并含 self doctor 自修复。注意 macOS/Windows 的 --sandbox 不构成安全边界。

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

- 任意版本并存与共享 payload 的多版本管理
- SubOS 隔离：项目锁文件、命名环境、rootless 沙箱
- 面向 agent 的接口：--agent-skill-doc、NDJSON、退出码约定
- self doctor 自检与一键修复

## 适用场景

- 同一台机器并行安装多个版本的 gcc/node 等工具链
- 团队通过提交 xlings.toml/lock 保证克隆环境一致
- 在沙箱 SubOS 中运行 agent 或不受信任代码

## 场景标签

 · 领域:开发工具/包管理

## 证据(README 行号)

> L3:  Universal package infrastructure with OS-like SubOS isolation.
> L10: One tool to install any version of anything, run it without root, and isolate
> L50: |**Agents**|`xlings subos exec`, exit codes that mean something, `XLINGS_AGENT_MODE=1`, an NDJSON interface|

## 星数曲线

```mermaid
xychart-beta
    title "openxlings/xlings 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-26", "2026-11-29", "2026-12-07", "2026-12-18"]
    y-axis "stars" 615 --> 623
    line [616, 617, 618, 619, 622, 622]
```

2026-11-19 616 → 2026-12-18 622（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3bab6f8e8008` · [字段定义](../../DATASET.md)*
