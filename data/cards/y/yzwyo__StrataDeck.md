# yzwyo/StrataDeck

⭐ 11 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/yzwyo/StrataDeck) · 个人维护 · 中文 README

**给 Strata 本地推理引擎做可视化管理与模型安装的桌面工具**

面向 Windows 的第三方 GUI 启动器，围绕 Strata（MIT）本地推理引擎提供：官方模型分段多线程下载与断点续传、第三方 GGUF 地址解析安装、引擎/Control/Terminal 分项更新、16 项运行参数表单化配置，以及按部件复用（n-gram/视觉/MTP）的多模型混搭模板。配置以相对路径存储，目录可整体搬移；提供 full/terminal-init/launcher-only 三种发行包，启动后暴露 OpenAI 兼容端点。仅支持 NVIDIA RTX（sm_75/86/89/120）CUDA 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 官方模型分段多线程下载，断点续传，装完自动切分生成模型包
- 第三方 GGUF 粘贴地址即装，自动识别分片与 mmproj
- 多模型按部件混搭复用 n-gram/视觉/MTP，省数十 GB 磁盘
- 16 项运行参数可视化，模板化保存与自愈重建

## 适用场景

- 不想敲命令行参数、想点界面安装和启动本地大模型
- 只下第三方模型分片一并复用已有 n-gram/视觉/MTP 部件
- 给 Strata 引擎做版本检查、离线包安装与更新
- 多套模型搭配保存为模板随时切换并整目录搬移

## 场景标签

 · 领域:LLM 本地推理/模型管理工具

## 证据(README 行号)

> L16: 把 Strata 本地推理变成"点几下就能用"的 Windows 桌面工具。
> L19: 版本和路径一改就报错。StrataDeck 在它外面做了一层可视化壳：**模型下载安装、引擎更新、参数调优、
> L116: 系统 | Windows 10 / 11 x64 |

## 星数曲线

```mermaid
xychart-beta
    title "yzwyo/StrataDeck 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 12
    line [4, 7, 8, 9, 10, 11, 11]
```

2026-12-16 4 → 2027-01-02 11（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `075d017a831e` · [字段定义](../../DATASET.md)*
