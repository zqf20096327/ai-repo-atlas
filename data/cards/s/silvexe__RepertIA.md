# silvexe/RepertIA

⭐ 34 · Python · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/silvexe/RepertIA) · [官网](https://t.me/RepertIA) · 个人维护

**为取证分析师在本地离线分析磁盘镜像、手机提取与无人机日志的取证工具**

面向数字取证的单机工具：通过本地 Web 界面分析磁盘/USB 镜像（E01、raw/dd、dmg）、iPhone 与 Android 全文件系统提取、无人机飞行日志、逻辑源、RAM 内存转储、WhatsApp 导出聊天等，集成 The Sleuth Kit、libewf、plaso、PhotoREC、bulk_extractor、ExifTool、libyal、iLEAPP 等工具并汇总为带筛选、时间线和预览的案例。可选本地语言模型（LM Studio、llama-server 或 Ollama）以英语/意大利语回答问题并引用文件与偏移；无模型时全部功能照常工作，数据不出本机。提供 Windows/macOS/Linux 安装包与便携版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 集成 The Sleuth Kit、plaso、libyal、iLEAPP/ALEAPP 等取证工具到统一案例界面
- 支持磁盘镜像、手机全文件系统提取、RAM 转储、WhatsApp 导出聊天等多类数据源
- 可选本地离线语言模型回答问题并引用文件、偏移与 inode，AI 结论标注待核实
- 基于 NIST CFTT/CFReDS 与 Joshua Hickman 公开数据发布可复现测试

## 适用场景

- 分析磁盘镜像恢复已删除文件并生成时间线
- 浏览 iPhone/Android 取证提取数据并检索聊天记录
- 离线环境下对涉案镜像做只读快速排查（triage）
- 在报告中导出经核实的对话与 AI 发现

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5:  Forensic analysis of disk and USB drive images, smartphone extractions and drone flight logs, with a local, offline
> L32: **RepertIA works completely WITHOUT artificial intelligence.** The local AI model is **not included** in the packag

## 星数曲线

```mermaid
xychart-beta
    title "silvexe/RepertIA 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 23 --> 35
    line [24, 25, 26, 28, 30, 31, 32, 33, 34, 34]
```

2026-12-02 24 → 2027-01-01 34（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7a8037a83ac6` · [字段定义](../../DATASET.md)*
