# HamzaShaikhAI/android-ai-optimizer

⭐ 4 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/HamzaShaikhAI/android-ai-optimizer) · [官网](https://hamzashaikhai.com/android-ai-optimizer/) · 个人维护

**让 AI agent 经 ADB 安全审计、精简并加速未 root 安卓手机的 MCP 工具包**

零依赖 Python 3.10+ MCP 服务器与 5 阶段 ADB 优化流水线，面向 Google Antigravity 及兼容 MCP 客户端。强制执行 Audit→Snapshot→UAD-NG 交叉核对→人工批准→执行→基准测试流程，所有修改型工具默认 dry_run=true，记录 undo 命令支持一键回滚；通过 UAD-NG 数据库交叉引用与本地 hard_blocklist.json 阻止移除关键 OEM 服务。无需 root，经 USB/无线 ADB 或 Termux+Shizuku 在设备上运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零依赖 MCP 服务器：10 个受限工具，禁止原生 shell 访问
- UAD-NG 数据库交叉核对与 neededBy 依赖警告、本地 hard_blocklist
- 所有修改默认 dry_run，日志记录完整回滚命令，支持 --undo-all
- SDK 感知适配 Android 9–15（bg-dexopt、Game Mode、Cached Apps Freezer 等）

## 适用场景

- 不用 root 给旧手机清理预装软件并释放内存
- 在 Antigravity 里用自然语言让 AI 代理执行安卓优化
- 需要可完全回滚、可审计的安卓精简方案
- OPPO/小米/三星等 OEM 设备的系统性后台调优

## 场景标签

 · 领域:Android 设备管理/性能优化工具

## 证据(README 行号)

> L27: **Android AI Optimizer** is an open-source **Model Context Protocol (MCP)** toolkit for **Google Antigravity** (IDE
> L122: Open the repository folder in Google Antigravity. .agents/mcp_config.json automatically registers mcp_server/serve
> L124: 1. **Stage 1 — Read-Only Audit:** `python scripts/audit_device.py` collects SDK level, OEM profile, RAM pressure, 

## 星数曲线

```mermaid
xychart-beta
    title "HamzaShaikhAI/android-ai-optimizer 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-08"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-05 3 → 2026-12-08 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `28e105c5ebfa` · [字段定义](../../DATASET.md)*
