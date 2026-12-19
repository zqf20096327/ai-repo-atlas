# EDvisasa/rtx4070-local-llm-tuning

⭐ 5 · PowerShell · 推送 2026-12-14 · [GitHub](https://github.com/EDvisasa/rtx4070-local-llm-tuning) · 个人维护 · 中文 README

**8GB显存笔记本跑35B本地LLM的调优配置与实测集合**

面向 RTX 4070 Laptop（8 GB VRAM）+ 32 GB 内存的端侧部署配置仓库：整理四个推理引擎（Strata、PolyStrata、kvmem、llama.cpp）的启动脚本（.bat/.json）、完整调优规范、实测基准表与避坑笔记，不含模型权重与引擎二进制；复用需先从各上游官方仓库安装引擎本体，再按目录原位放入配置并替换本机路径占位符。自制内容以 MIT 许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四引擎在 8 GB 显存上的实测基准（Prefill/Decode 速度与显存占用表）
- 256K 上下文的 KV 显存方案与分层持久化配置
- Windows 大页、WDDM 环境变量、混合 CPU 线程绑定等避坑记录
- 仅收录纯文本配置与启动脚本，不含模型权重与二进制

## 适用场景

- 在 8 GB 显存笔记本上部署运行 35B MoE 量化模型并复现基准
- 参考避坑笔记调整 KV 缓存与显存参数
- 获取四引擎的现役启动脚本与部署规范

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L6: 本仓库整理并公开在 **8 GB 显存笔记本 + 32 GB 内存** 上压榨 35B MoE / 27B 端侧大模型的完整调优参数、实测基准、避坑笔记、多仓上游巡检工具以及各引擎现役启动脚本。
> L26: ├── AGENTS.md                  # 四引擎完整部署规范、硬件调优铁律与全量基准表
> L32: 1. **安装对应上游引擎**：各引擎目录（`strata/`、`polystrata/`、`kvmem-poly/`、`llama-main/`）请先从各自官方仓库获取程序本体，再将本仓库对应路径下的 `.bat` 与 `.js

## 星数曲线

```mermaid
xychart-beta
    title "EDvisasa/rtx4070-local-llm-tuning 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-12 3 → 2026-12-19 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `414384155d97` · [字段定义](../../DATASET.md)*
