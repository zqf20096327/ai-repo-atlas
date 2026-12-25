# catanet/orchalyst

⭐ 4 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/catanet/orchalyst) · [官网](https://catanet.io/) · 组织维护

**检查 Orchestrator 项目模型路由与评审策略漂移并预览修复的终端工具**

面向使用 Orchestrator 的开发者的 Python 终端工具：读取宿主机上各项目的 coordinator/worker/reviewer 保存默认值、运行中会话与模型目录，标记与最新模型或设置不一致的路由和评审策略，并在写入前预览完整修复方案；所有检查均有对应 CLI 命令并支持 JSON 输出。带键盘驱动的 TUI 应用，提供 Claude Code 插件拦截不符合设置的启动与内置评审。变更前自动备份，可恢复；安装本身不改任何项目，需在持有项目的宿主机上注册。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 键盘驱动 TUI 与逐项 CLI 命令两种形态，检查支持 JSON 输出
- setup/restore 默认仅预览，需 --apply 或确认才写入，写入前自动备份并可恢复
- 对比保存默认值、运行中 coordinator 会话、worker 层级与宿主机最新模型目录
- 支持多宿主机 inventory，含 Windows 上的 WSL 发行版与命名 SSH 主机（只读）

## 适用场景

- 新模型上线后批量核对各项目角色模型默认值是否落后
- 排查运行中的 coordinator 会话与已保存配置不一致的情况
- 统一关闭项目里会发到 PR 的内置评审触发器
- 跨多台宿主机盘点 Orchestrator 项目的策略状态

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L25: orchalyst checks how your Orchestrator projects route models and deliver PR reviews. It compares each project's sav
> L69: orchalyst is built for Linux, WSL and Windows. CI runs on Ubuntu and on Windows with Python 3.10 and 3.15. Selected

## 星数曲线

```mermaid
xychart-beta
    title "catanet/orchalyst 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-23 4 → 2026-12-25 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `27893b59cf3b` · [字段定义](../../DATASET.md)*
