# yzguy128/tokenburner

⭐ 4 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/yzguy128/tokenburner) · 个人维护

**Linux 本地 LLM 引擎统一管理窗口：启停切换与版本跟进**

GTK4 桌面应用，把多个本地 LLM 推理引擎放进一个窗口管理：从启动脚本读取模型、量化、GPU 布局与端口，支持启动/停止/两键切换、收藏页、空闲后自动切回默认模型的 Idle Protection。可粘贴 GitHub 链接自动构建引擎、一键补装缺失构建工具、查看新提交并由本地运行中的模型比对更新建议（不发送在线 AI）。仅支持 Linux 桌面与 AMD/NVIDIA 显卡，需 Python 3.10+、GTK 4.10+、PyGObject。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个窗口启停/切换 llama.cpp、vLLM 等引擎，切换前等待显存释放
- 实时显示每块显卡显存与 GPU 布局（AMD/NVIDIA，支持多卡）
- 从 GitHub 链接拉取、检查工具、终端内构建引擎并一键补装缺失工具
- 更新由本地运行中的模型读取指南并比对提交，无内容发送在线 AI

## 适用场景

- 家里多引擎共享一套显卡时，统一管理启动脚本和端口
- 在两张卡的多卡引擎与单卡引擎间两键切换
- 跟进 llama.cpp/vLLM 新提交并在本地重建引擎

## 场景标签

 · 领域:LLM 基础设施/本地推理管理

## 证据(README 行号)

> L5:  Run your local LLM engines from one window, and stay current with new commits for your favorite open source engines
> L6: Start, stop and switch llama.cpp, vLLM, or anything else you start with a Bash script.
> L69: Tokenburner puts all of that in one window. You keep your own engines and scripts; the app keeps track of them.

## 星数曲线

```mermaid
xychart-beta
    title "yzguy128/tokenburner 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `581bba4701db` · [字段定义](../../DATASET.md)*
