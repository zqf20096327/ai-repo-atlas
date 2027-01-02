# PierpaoloPernici/bexe

⭐ 13 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/PierpaoloPernici/bexe) · [官网](https://basaltllm.com/) · 个人维护

**本地终端 TUI：启动并监控 Basalt 推理服务器**

用 Rust 编写的终端 UI，面向运行 Basalt 推理服务器的用户：浏览与预览 JSON 配置、交互式选择并启动服务器，仪表盘展示 prefill/decode 吞吐、请求统计、GPU/VRAM 负载与功耗温度、彩色日志，并支持模型的加载/休眠/唤醒/卸载控制（调用 Basalt 的 /v1/load 等端点）。提供脚本友好的 CLI 与可选 Rex 终端集成；构建/预览无需 Basalt 或 GPU，实际服务需本地 Basalt 安装与受支持硬件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 交互式配置选择器与编辑后自动校验（调用 Basalt config check）
- 仪表盘实时显示吞吐率、请求数、GPU/VRAM/功耗温度（读取 /metrics）
- 模型加载、休眠、唤醒、卸载的会话内控制
- 预编译安装脚本 + cargo 源码安装，支持 Linux/Windows/macOS

## 适用场景

- 在终端内启动和管理本地 Basalt 推理服务器
- 实时监控本地 LLM 服务的吞吐与 GPU 硬件状态
- 按需加载/卸载模型以释放显存

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: Bexe is a lightweight terminal UI written in Rust for launching and monitoring Basalt inference servers.
> L11: Browse configurations, preview model settings, launch inference servers and monitor live performance — all without 
> L45: configurations without Basalt, Rex or a GPU. Serving requires a working local

## 星数曲线

```mermaid
xychart-beta
    title "PierpaoloPernici/bexe 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 14
    line [5, 6, 8, 10, 11, 13, 13]
```

2026-12-21 5 → 2027-01-02 13（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1f8fce11f739` · [字段定义](../../DATASET.md)*
