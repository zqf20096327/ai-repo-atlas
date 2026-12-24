# openxlings/xlings

⭐ 623 · C++ · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/openxlings/xlings) · [官网](https://index.xlings.org) · 组织维护 · 中文 README

**多版本无 root 包管理基础设施，支持 SubOS 隔离与 Agent 调用**

跨 Linux/macOS/Windows 的包管理基础设施：以 xpkg 格式安装任意版本的工具与依赖，支持多版本并存切换、无 root 运行、去中心化索引，以及通过 SubOS 实现项目级环境隔离直至 rootless 沙箱。面向 Agent 提供机器接口（--agent-skill-doc、XLINGS_AGENT_MODE、NDJSON、subos exec）与自修复命令 self doctor --fix。macOS/Windows 上沙箱仅隔离用户目录，官方声明不构成安全边界。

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

- 任意版本并存安装与切换（如 gcc@16 与 gcc@11 共存）
- SubOS 环境隔离，Linux 上支持基于 bwrap 的 rootless 沙箱
- Agent 就绪：skill 文档、NDJSON 接口、专用沙箱执行命令
- self doctor --fix 一键自检与修复，xlings.lock 锁定版本供 CI 校验

## 适用场景

- 在同一台机器管理多个互不冲突的工具链版本
- 用 xlings.toml 和 lock 文件让团队与 CI 使用一致环境
- 为 Agent 或不受信代码提供沙箱化执行工作区

## 场景标签

 · 领域:开发工具/包管理

## 证据(README 行号)

> L3:  Universal package infrastructure with OS-like SubOS isolation.
> L50: |**Agents**|`xlings subos exec`, exit codes that mean something, `XLINGS_AGENT_MODE=1`, an NDJSON interface|
> L77: **Agents and untrusted code in a sandbox** — guide

## 星数曲线

```mermaid
xychart-beta
    title "openxlings/xlings 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-07", "2026-12-22", "2026-12-24"]
    y-axis "stars" 616 --> 624
    line [617, 618, 619, 622, 623, 623]
```

2026-11-25 617 → 2026-12-24 623（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c6e787b87374` · [字段定义](../../DATASET.md)*
