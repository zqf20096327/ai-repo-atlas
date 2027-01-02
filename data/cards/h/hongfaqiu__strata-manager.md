# hongfaqiu/strata-manager

⭐ 115 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/hongfaqiu/strata-manager) · [官网](https://strata-manager.cosfoc.com) · 组织维护 · 中文 README

**为本地推理引擎 Strata 提供模型与服务的桌面管理工作台**

面向 Niko1221/Strata 本地 LLM 推理引擎的开源桌面管理应用（Tauri 2 构建，MIT 许可）。功能覆盖：一键安装与更新带签名的引擎包（Windows/Linux x86_64，失败自动回滚）、模型发现与下载（含 GGUF 复用、量化适配内存判断）、服务启停与多 GPU 监控、流式聊天与 API/MCP 连接验证、API 用量统计、调优与基准测试（可选匿名分享排行榜）。支持 10 种界面语言，含简体中文；Linux 另提供实验性无头服务器模式。运行时引擎与模型权重需另行安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键安装/更新签名引擎包，新引擎先测试启动、失败自动回滚
- 模型目录含 Qwen3.8-Flash-Next、Swift 1.5 等，可复用已有 GGUF 并按显存判断适配
- API 用量统计、调优建议与基准测试（TTFT/预填充解码速率等指标）
- 支持 Windows 任务栏监视器、AMD ADLX/Linux amdgpu 传感器读取

## 适用场景

- 在同一工作台完成 Strata 引擎安装、模型下载与服务启动
- 监控本地 API 的请求量、成功率与生成速度趋势
- 对同一模型不同量化做并发基准测试并导出 JSON/CSV 报告

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L19: **Strata Manager is an open-source desktop management app for Niko1221/Strata, a local large language model inferen
> L29: Strata is an open-source local LLM inference engine. It coordinates GPU memory, RAM and CPU resources to run suppor
> L34: |**Strata Manager**|Prepare and inspect the runtime, manage local models and configurations across Strata versions,

## 星数曲线

```mermaid
xychart-beta
    title "hongfaqiu/strata-manager 星数(近 21 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 69 --> 119
    line [73, 74, 75, 76, 77, 88, 90, 93, 95, 98, 99, 101, 102, 103, 105, 109, 111, 112, 113, 115, 115]
```

2026-12-03 73 → 2027-01-02 115（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `5d7629ad9a2a` · [字段定义](../../DATASET.md)*
